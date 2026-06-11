# Research: sources/bpf-next/drivers/cpufreq/pasemi-cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/pasemi-cpufreq.c`
- Purpose: cpufreq driver for PA Semi PWRficient using astate transitions through SDC/Gizmo MMIO blocks.
- Important symbols: `pas_freqs[]` mapping five astates, `get_astate_freq()`, `set_astate()`, `current_astate`, and the two mapped bases `sdcpwr_mapbase`/`sdcasr_mapbase`.
- Key logic: init maps SDC/Gizmo resources from OF, reads frequency per astate from hardware, determines current astate, and exposes a frequency table; target writes the selected astate to all online CPUs and updates `ppc_proc_freq`.
- Dependencies/configuration: OF compatibles for PA6T/`pasemi,pwrficient`, PowerPC globals like `ppc_proc_freq`, per-CPU astate registers.
- Integration role: platform-specific cpufreq provider for PA Semi systems with shared astate control.
- Risks: global MMIO mappings and global `current_astate`; target updates all online CPUs rather than only one policy CPU; cleanup intentionally avoids unmapping after system is running.
- Study notes: this file is straightforward. The main hardware abstraction is “astate index -> frequency” with system-wide updates.
