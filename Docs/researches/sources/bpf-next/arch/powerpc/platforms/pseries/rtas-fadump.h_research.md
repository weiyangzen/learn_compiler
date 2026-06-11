# Research: sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.h

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/rtas-fadump.h`
- Purpose: defines the firmware-assisted dump memory structures, section IDs, limits, and parsing helpers used by `rtas-fadump.c`.
- Key symbols/config: section constants distinguish firmware-owned CPU/HPTE/real-mode regions from OS-defined parameter area; `struct rtas_fadump_mem_struct` is a fixed 10-section v1 layout; register-save parsing uses `rtas_fadump_reg_save_area_header`, `rtas_fadump_reg_entry`, and `RTAS_FADUMP_SKIP_TO_NEXT_CPU`.
- Dependencies/integration/risk: this is ABI-facing layout code, so packing, endian fields, and constants are critical. Worth studying alongside PAPR section-count limits because higher-level code depends on these hard maxima.
