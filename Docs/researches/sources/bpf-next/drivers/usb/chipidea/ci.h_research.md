# Research: sources/bpf-next/drivers/usb/chipidea/ci.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci.h`
- Purpose: master internal header for the ChipIdea driver family: controller state, endpoint abstraction, role abstraction, register-index mapping, and low-level access helpers.
- Important symbols: `struct ci_hdrc`, `struct ci_hw_ep`, `struct ci_role_driver`, `struct hw_bank`, enums `ci_hw_regs`, `ci_role`, `ci_revision`, inline role helpers, `hw_read()/hw_write()`, `ci_otg_is_fsm_mode()`.
- Dependencies/integration: ties together host, gadget, OTG, ULPI, debugfs, and glue drivers. It also bridges generic platform data from `<linux/usb/chipidea.h>` with controller-specific state.
- Risks/study notes: `ci_role_start()` mutates `ci->role` only after successful start, but `ci_role_stop()` clears it before invoking stop, so stop callbacks must not rely on `ci->role`. The inline register helpers implement masked RMW semantics and an i.MX28-specific write path.
