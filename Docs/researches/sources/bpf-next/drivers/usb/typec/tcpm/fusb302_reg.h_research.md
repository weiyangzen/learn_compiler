# Research: sources/bpf-next/drivers/usb/typec/tcpm/fusb302_reg.h

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/fusb302_reg.h`
- **Purpose:** Register map and token definitions for FUSB302.
- **Key symbols/config:** Defines all register offsets, bit masks, toggle states, FIFO tokens, and interrupt/status bits used by `fusb302.c`.
- **Dependencies/integration:** Shared only by the FUSB302 driver in this subset.
- **Risks:** Several mask constants are raw numeric fields rather than `GENMASK`, so callers must know exact encoding rules. Misuse here would directly corrupt low-level controller behavior.
- **Study notes:** This header is essential for following the tokenized PD FIFO protocol implemented in `fusb302_pd_send_message()` / `fusb302_pd_read_message()`.
