# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.h

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css-params.h`
Purpose: public declarations for the parameter-construction entry points used by the CSS runtime.

Important symbols/configuration:
- Exposes `imgu_css_cfg_acc()`, `imgu_css_cfg_vmem0()`, `imgu_css_cfg_dmem0()`, and `imgu_css_cfg_gdc_table()`.

Dependencies:
- Depends on types declared elsewhere (`struct imgu_css`, `struct ipu3_uapi_flags`, ABI param structs), but intentionally keeps this header minimal.

Integration role:
- Included by `ipu3-css.c` so streaming code can build/update accelerator clusters and late-bound ISP memories.

Risks:
- No local includes or forward declarations beyond function signatures, so type completeness depends on includer order.

Study notes:
- This header marks the functional seam between “parameter synthesis” and “streaming/runtime orchestration”.
