# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/icl.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/icl.c`
Purpose: Ice Lake platform descriptor built as a small delta over Cannon Lake.

Important symbols/configuration:
- `icl_pfear_map` extends PFEAR decoding with an extra bucket.
- `ext_icl_pfear_map[]` prepends `cnp_pfear_map` and appends Ice Lake-specific entries.
- `icl_reg_map` mostly reuses Cannon Lake offsets/maps but changes `ppfear_buckets`, LTR ignore max, and SLP_S0 step.
- `icl_pmc_dev` only sets `.map`, relying on generic defaults.

Dependencies:
- Entirely depends on shared tables from `cnp.c` and types/constants from `core.h`.

Integration role:
- Selected in `core.c` for Ice Lake and one Tremont alias.
- Demonstrates the incremental inheritance pattern used by later platform files.

Risks:
- Minimal logic means correctness relies on Cannon Lake compatibility assumptions remaining true for all reused fields.

Study notes:
- Good baseline example of a pure data-only platform port with no custom init or suspend behavior.
