# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_mem_ops.h`
- Purpose: public declarations for LiquidIO core-memory read/write helpers.
- Important API: `octeon_read_device_mem64()`, `octeon_read_device_mem32()`, `octeon_write_device_mem32()`, `octeon_pci_read_core_mem()`, and `octeon_pci_write_core_mem()`.
- Integration role: provides a narrow device-memory access surface over the more complex BAR1 remap logic implemented in `octeon_mem_ops.c`.
- Dependencies: callers need `struct octeon_device`; semantics assume BAR1-mapped core memory and the platform-specific function-pointer setup done elsewhere.
- Risks: no size/alignment validation is visible in the API layer; correct address range selection is entirely caller responsibility.
- Study notes: this header is thin; most of the real behavior is in the C file.
