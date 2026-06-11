# Research: sources/binutils-gdb/gprofng/common/cpu_frequency.h

Source group: `group-000455-1f0e3777e712`
Grouped report: `Docs/researches/groups/group-000455-1f0e3777e712_research.md`

## `sources/binutils-gdb/gprofng/common/cpu_frequency.h`

- Purpose: header-local implementation for estimating CPU frequency and detecting whether Linux CPU frequency scaling or Intel turbo mode may affect measurements.
- Important symbols/config: `COL_CPUFREQ_NONE`, `COL_CPUFREQ_SCALING`, and `COL_CPUFREQ_TURBO` are mode bits. `get_max_turbo_freq(int model)` is an x86-only heuristic table of turbo increments by Intel model. `get_cpu_frequency(uint8_t *mode)` parses `/proc/cpuinfo` and selected sysfs `cpufreq`/`intel_pstate` files, returning the maximum observed/estimated MHz across CPUs.
- Dependencies: uses Linux procfs/sysfs paths, libc file/string parsing APIs, and x86 model/family values parsed from `/proc/cpuinfo`. It is implemented as `static` functions in a header, so every includer gets its own copy.
- Integration role: gives the collector/reporting code a cheap runtime estimate of nominal or boosted frequency and annotates whether frequency scaling/turbo were plausibly enabled during collection.
- Risks and study notes: logic is heuristic rather than authoritative. Turbo estimation depends on a hardcoded, incomplete model table and comments explicitly call it “rough”; unsupported/newer models return `0` turbo uplift. The implementation is Linux-specific and mixes procfs text parsing with sysfs policy inspection, so portability is limited. The header comment warns that equivalent logic is copy-pasted elsewhere, which creates consistency risk. It also relies on several libc declarations not included directly in this header, so successful compilation depends on includer context or transitive includes.
