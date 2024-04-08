Wireguard peer public keys are random 44-character [Base64](https://en.wikipedia.org/wiki/Base64)-encoded strings, and are generally not well-suited to serve as humanly-readable representations. `sX9vUJ6y0BDf6hO8nbxlsKXVt+W9lra5KBaS7aUtgba=` is great as a machine-readable key, but not so much as a peer name in notifications.

One way to get around this is to generate a so-called *vanity key*. This is a Wireguard key whose public key starts with some memorable few characters, like `joe///A7bVbTv2OVM3jzx2PeHw7EldrkyB8tkz31Oi0=`. Generating these requires brute force and can take days and weeks, depending on how many characters you require. Seven characters may take literal months.

You can find a generator [here](https://github.com/axllent/wireguard-vanity-keygen), [here](https://github.com/warner/wireguard-vanity-address) is another. 

Regardless of whether or not a vanity key is used, peers will be referred to in notifications by the first **seven** characters of their public key, with the first character in capital form if applicable, and the following in lowercase. In addition, if a `/` is encountered in the name, it will be cropped to the character up to (and excluding) the slash. Furthermore, if a `+` is encountered followed by an integer `1-3`, it will be read as that order *electrical phase* of the peer, in line with the intended use-case of the program. If it is followed by anything else, it will be cropped as if the `+` were a `/`.

### Examples

* `sTAtIoNhavzbLRYFj3Kd5kvwr570HjpiwrfO2t+A42w=` becomes `Station` (cropped due to its length)
* `joe///A7bVbTv2OVM3jzx2PeHw7EldrkyB8tkz31Oi0=` becomes `Joe` (cropped up to the `/` slash)
* `wORK+1/fHCM12yay8WUit31S3bxvRtulWnSQdxDeGab=` becomes `Work (phase 1)` (phase given by the number after `+`)
* `HoMe+J6y0BDf6hO8nbXlsKXVt+W9l4a5KBaS7aUtGba=` becomes `Home` (since the `+` is not followed by a number `1-3`)
