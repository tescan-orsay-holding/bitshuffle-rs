# bitshuffle-rs

Unsafe-only Rust FFI bindings for the core upstream Bitshuffle API.

The crate builds Bitshuffle and LZ4 from the bundled `bitshuffle/` git submodule
and exposes Bitshuffle's LZ4 compression and decompression functions.

## Licensing

The Rust bindings and Bitshuffle are licensed under MIT. The bundled LZ4
library is licensed under BSD-2-Clause. Both licenses apply to the compiled
library. Include [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)
with binary distributions.

## Submodule

Clone with submodules:

```sh
git clone --recurse-submodules <repo-url>
```

Or initialize the submodule after cloning:

```sh
git submodule update --init --recursive
```
