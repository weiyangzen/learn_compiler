# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-spi.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-spi.c`
- Purpose: SPI4 interface startup/restart orchestration for supported Octeon parts, implemented as a callback-driven state machine.
- Important symbols: callback table `cvmx_spi_callbacks`; sequencing entry points `cvmx_spi_start_interface` and `cvmx_spi_restart_interface`; default stages `cvmx_spi_reset_cb`, `cvmx_spi_calendar_setup_cb`, `cvmx_spi_clock_detect_cb`, `cvmx_spi_training_cb`, `cvmx_spi_calendar_sync_cb`, `cvmx_spi_interface_up_cb`.
- Dependencies/config: only active on CN38XX/CN58XX; uses many SPI/STX/SRX/GMX CSR unions plus timing from `cvmx_sysinfo_get()->cpu_clock_hz`; `INVOKE_CB` aborts on first non-zero callback result.
- Integration role: centralizes low-level SPI link bring-up but allows board/platform code to replace individual phases through `cvmx_spi_set_callbacks`.
- Risks: long busy-wait polling and fixed delays dominate flow; timeouts are runtime-sensitive to `cpu_clock_hz`; restart intentionally skips calendar setup, so callers must preserve compatible calendar state.
- Study notes: the code assumes both Tx and Rx clocks exist even in half-duplex modes, and calendar tables are generated as simple round-robin port groups of four.
