# Research: sources/bpf-next/drivers/cpufreq/cpufreq-nforce2.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq-nforce2.c`
Purpose: legacy cpufreq driver for NVIDIA nForce2 systems that changes CPU frequency indirectly by programming chipset FSB PLL settings.

- Important symbols/config:
  - Module params `fid` and `min_fsb`; `fid` is the CPU multiplier times 10.
  - `nforce2_calc_pll()` / `nforce2_calc_fsb()` translate between desired FSB and chipset PLL encoding.
  - Global state `nforce2_dev`, `fid`, `min_fsb`, `max_fsb`.
- Runtime behavior: frequency requests are converted to target FSB, then `nforce2_set_fsb()` steps one MHz at a time toward the target while rewriting all PLL registers.
- Dependencies: PCI config-space access to the nForce2 southbridge and subdevice 5, cpufreq core, legacy x86 `cpu_khz`.
- Integration role: standalone chipset-specific cpufreq driver with explicit warnings about instability.
- Risks:
  - The file itself warns FSB changes may be unstable and can cause crashes/data loss.
  - CPU multiplier auto-detection is approximate and rounded to 0.5 steps.
  - Transition code does not report failures back through `cpufreq_freq_transition_end()`; it logs but still returns success from `nforce2_target()`.
- Study notes: unlike modern per-CPU DVFS drivers, this changes the system bus clock via chipset registers, which explains the strong safety caveats.
