# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-lpc.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-lpc.c`
- Purpose: provides LPC I/O accessors for PowerNV, optionally installs special ISA I/O ops, and exposes raw LPC access through debugfs.
- Important symbols/config: `opal_lpc_in{b,w,l}()`, `opal_lpc_out{b,w,l}()`, `opal_lpc_io`, debugfs handlers `lpc_debug_read()/write()`, global `opal_lpc_chip_id`, DT `"ibm,power8-lpc"` with `"primary"` and optional `"ranges"`.
- Dependencies: OPAL LPC read/write calls, ISA bridge init, debugfs, endian conversion helpers, usercopy APIs.
- Integration role: during init finds the primary LPC bus, either uses direct MMIO (`isa_bridge_init_non_pci`) or installs OPAL-backed port I/O hooks via `ppc_pci_io`/`isa_io_special`.
- Risks: raw debugfs access is privileged but very powerful; endian handling is subtle and split by access size and kernel endianness; only one LPC bus is supported even though OPAL can address multiple.
- Study notes: debugfs `"fw"` supports 1/2/4-byte accesses, but `"io"`/`"mem"` force byte accesses; the comments explain the awkward OPAL BE32 packing semantics.
