# Research: sources/bpf-next/arch/sh/include/mach-common/mach/mangle-port.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/mach-common/mach/mangle-port.h`
Endian-mangling policy for PCI/ISA I/O accesses when `CONFIG_SWAP_IO_SPACE` is enabled. The `ioswab*` and `__mem_ioswab*` macros distinguish preserving value vs. byte address during swapped accesses; integration is low-level port I/O, and misuse can produce subtle endian bugs in string/raw transfers.
