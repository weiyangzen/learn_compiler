# Research: sources/bpf-next/include/memory/renesas-rpc-if.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/memory/renesas-rpc-if.h`
- Purpose: core API for Renesas RPC-IF/XSPI memory interface drivers, modeling a flash operation and exposing software/hardware init plus direct/manual transfer helpers.
- Important symbols: `enum rpcif_data_dir`, `struct rpcif_op` (nested command/address/dummy/option/data phases), `enum rpcif_type`, `struct rpcif`, and functions like `rpcif_prepare()`, `rpcif_manual_xfer()`, `rpcif_dirmap_read()`, `xspi_dirmap_write()`.
- Dependencies: `pm_runtime`, device model, basic integer types; consumers are likely SPI NOR/HyperFlash controller drivers.
- Integration role: abstracts operation framing for memory-mapped and manual transfers, allowing controller-specific code to populate one composite op structure rather than piecemeal register sequencing.
- Risks: `struct rpcif_op` contains several independently parameterized phases with DDR/bus-width flags; inconsistent combinations are easy to construct. The `data.buf` union is direction-sensitive and untyped.
- Study notes: this header is declarative; understanding transfer semantics starts with how `rpcif_prepare()` derives `offs`/`len` from `rpcif_op`.
