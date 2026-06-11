# Research: sources/bpf-next/drivers/mfd/lm3533-ctrlbank.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/lm3533-ctrlbank.c`
Purpose: helper library for LM3533 control banks, exporting per-bank enable/disable and brightness/current/PWM configuration APIs for child drivers.  
Important symbols/configuration: `lm3533_ctrlbank_*` functions compute bank-relative register addresses from control-bank ID and validate current/PWM ranges against device limits.  
Dependencies/integration: entirely layered on the core helper exports from `lm3533-core.c`; no probe path, just exported symbol surface for backlight/LED children.  
Risks/study notes: this is effectively an internal ABI; register layouts and range constants matter because children likely trust these helpers completely.
