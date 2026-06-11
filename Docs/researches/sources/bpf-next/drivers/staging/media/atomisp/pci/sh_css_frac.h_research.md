# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_frac.h

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_frac.h`
Defines signed/unsigned fixed-point fitting helpers for packing generic 16-bit-precision values into ISP register-width values via `sDIGIT_FITTING()` and `uDIGIT_FITTING()`. It depends on `mamoiada_params.h` for `ISP_VEC_ELEMBITS` and is used in parameter conversion paths; study the shift/clamp rules because the helpers only downshift/truncate and never rescale upward.
