# Research: sources/bpf-next/arch/mips/cavium-octeon/csrc-octeon.c

Source group: `group-000769-25be606c59e3`
Grouped report: `Docs/researches/groups/group-000769-25be606c59e3_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/csrc-octeon.c`
- Purpose: Octeon clocksource, delay, and synchronized counter setup.
- Important symbols: `octeon_setup_delays()` computes `preset_lpj`, `octeon_udelay_factor`, `octeon_ndelay_factor`, and clock ratio fields `rdiv/sdiv/f`; `octeon_init_cvmcount()` synchronizes per-core `cvmcount` to a shared hardware clock; `clocksource_mips` and `sched_clock()` expose the counter; `__udelay/__ndelay/__delay/octeon_io_clk_delay` busy-wait against `cvmcount`.
- Dependencies/integration: uses Octeon CSR definitions for boot/clock counters and exports delay helpers for the rest of the kernel.
- Risks: inline MIPS64 multiply/high-half arithmetic is architecture-specific; delay correctness depends on CPU/I/O clock ratio setup and model detection; busy-wait loops assume monotonic `cvmcount`.
- Study notes: CPU type branches matter: OCTEON2 reads `CVMX_MIO_RST_BOOT`, OCTEON3 reads `CVMX_RST_BOOT`.
