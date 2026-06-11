# Research: sources/bpf-next/include/linux/ppp-comp.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/ppp-comp.h`
PPP compression plugin interface. `struct compressor` defines transmit and receive side alloc/init/reset/compress/decompress/stat hooks, module ownership, and extra-SKB requirements; the header also sets compile-time inclusion toggles for compression methods and defines decompressor error codes. Integration role is between PPP core and compression algorithm modules via `ppp_register_compressor()`. Risks include asymmetric state handling across compress/decompress paths and the semantic difference between `DECOMP_ERROR` and `DECOMP_FATALERROR`, which exists for protocol/patent-driven behavior.
