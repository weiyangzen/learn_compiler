# Research: sources/bpf-next/arch/mips/lantiq/clk.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/clk.c`
Purpose: minimal Lantiq clock framework glue plus platform timer initialization.

Important symbols/configuration: static clock array `cpu_clk_generic[4]` stores CPU/FPI/IO/PPE rates; exported accessors are `clk_get_cpu/fpi/io/ppe`; generic rate/mux operations are thin wrappers on `struct clk`; `plat_time_init()` calls `ltq_soc_init()`, computes `mips_hpt_frequency` using `get_counter_resolution()` (`rdhwr $3`), and primes CP0 compare.

Dependencies/integration: depends on Lantiq-specific `struct clk` from local `clk.h`, on SoC init from `prom.h`, and on MIPS timekeeping globals. It is the bridge between SoC clock description and kernel timer calibration.

Risks: custom clock API is intentionally simple; `clk_enable`/`activate` return `-1` when unsupported rather than noop success; `get_counter_resolution()` assumes MIPS32r2 `rdhwr` availability.

Study notes: the interesting point is that timer frequency is derived from CPU clock divided by hardware counter resolution, not directly from raw CPU Hz.
