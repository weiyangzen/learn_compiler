# Research: sources/bpf-next/drivers/mmc/core/pwrseq_simple.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/pwrseq_simple.c`
- Purpose: generic power-sequence provider with optional external clock, reset-controller support, reset GPIO arrays, and configurable delays.
- Important symbols/configuration: `struct mmc_pwrseq_simple`; properties `post-power-on-delay-ms` and `power-off-delay-us`; optional `ext_clock`; optional shared reset control if exactly one `reset-gpios` phandle is present, otherwise GPIO-array fallback; `mmc_pwrseq_simple_pre_power_on()`, `post_power_on()`, `power_off()` implement the sequence.
- Dependencies: pwrseq registry, clocks, reset framework, GPIO arrays, firmware properties/OF.
- Integration role: default reusable provider for common “assert reset, enable clock, deassert reset, delay” board designs.
- Risks: `mmc_pwrseq_simple_set_gpios_value()` allocates a bitmap on each transition and silently does nothing on allocation failure; behavior changes depending on whether reset is modeled as reset-controller or GPIOs; delay properties are optional and unvalidated beyond type.
- Study notes: probe logic is mostly resource discovery; sequencing itself is compact and easy to trace.
