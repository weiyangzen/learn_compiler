# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_prbs.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/ia_css_prbs.h`
Public config for pseudo-random bit sequence input mode. `enum ia_css_prbs_id` plus `struct ia_css_prbs_config` carry generator identity, blanking, and seeds. Marked deprecated/non-portable, so it is mainly legacy input-system glue. Risk is API drift because `N_CSS_PRBS_IDS` must be kept in sync manually.
