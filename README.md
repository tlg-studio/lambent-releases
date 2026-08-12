# lambent releases

Release artifacts for the `lambent` CLI — published binaries and checksums.
There is no source code here.

Lambent's source lives in a private repository. The product is at
**https://app.lambentlabs.ai**.

## Installing

macOS and Linux:

```
brew install tlg-studio/tap/lambent
```

Once installed, `lambent version` prints what you're running.

Windows support is on the way; this README will name the command when it works.

## What lives here

Each tagged release publishes one archive per platform, plus a `checksums.txt`.
The archives hold the `lambent` binary and nothing else. Publishing is automated
by GoReleaser — nothing here is uploaded by hand.

The Homebrew formula itself lives in
[tlg-studio/homebrew-tap](https://github.com/tlg-studio/homebrew-tap); it points
at the binaries published here.
