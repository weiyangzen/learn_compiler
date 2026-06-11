# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pemx-defs.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pemx-defs.h`
- Purpose: low-level CSR address map and typed 64-bit register layouts for `PEMX`, the Octeon PCIe block handling BAR windows, config cycles, interrupt state, credits, and debug/diagnostic status.
- Important symbols: `CVMX_PEMX_*` macros compute MMIO addresses from `block_id`/`offset`; unions such as `cvmx_pemx_bar_ctl`, `cvmx_pemx_ctl_status`, `cvmx_pemx_dbg_info`, `cvmx_pemx_int_*`, and `cvmx_pemx_tlp_credits` expose field-level programming.
- Dependencies/integration: depends on `CVMX_ADD_IO_SEG`, `uint64_t`, and `__BIG_ENDIAN_BITFIELD`; intended to be consumed by higher-level PCIe/SoC code that reads and writes these CSRs directly.
- Risks/study notes: address formulas silently mask `block_id` to 1 and small `offset` widths, so invalid callers alias valid registers; bitfield ABI is endianness-sensitive; several layouts have chip-specific overlays (`cn61xx`), so readers must match the union view to the active SoC revision.
