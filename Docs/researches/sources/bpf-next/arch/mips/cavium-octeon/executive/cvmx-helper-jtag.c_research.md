# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-jtag.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-helper-jtag.c`
- Purpose: low-level QLM JTAG programming helpers used for errata workarounds and lane programming.
- Important symbols: `cvmx_helper_qlm_jtag_init()` programs JTAG clock division and bypass masks; `cvmx_helper_qlm_jtag_shift()` shifts 1-32 bits and polls completion; `cvmx_helper_qlm_jtag_shift_zeros()` batches zero shifts; `cvmx_helper_qlm_jtag_update()` commits the loaded chain.
- Dependencies/integration: uses CIU QLM JTAG CSR definitions and `cvmx_sysinfo_get()->cpu_clock_hz`.
- Risks: direct hardware programming path; model-specific select/bypass behavior for CN52XX and CN56XX pass1; polling loops assume CSR completion.
