# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx.h`
Purpose: central CVMX foundation header providing address-space macros, pointer/physical conversions, 64-bit MMIO accessors, CSR helpers, core/node/cycle queries, bit-manipulation helpers, and common includes. Important symbols: `CVMX_ADD_IO_SEG`, `cvmx_ptr_to_phys`, `cvmx_phys_to_ptr`, `cvmx_write_csr`, `cvmx_read_csr`, `cvmx_send_single`, `cvmx_get_core_num`, `cvmx_get_cycle`, `CVMX_WAIT_FOR_FIELD64`, and `cvmx_octeon_num_cores`.

Dependencies/integration: aggregates many Octeon block definition headers and underpins almost every other CVMX header in this subset. Risks/study notes: MMIO ordering behavior is encoded here (`cvmx_write_csr` forces an RSL readback), pointer translation differs for 32/64-bit modes and XKPHYS/kseg cases, and timeout helpers depend on valid `cvmx_sysinfo_get()->cpu_clock_hz`.
