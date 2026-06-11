# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ctrl.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-ctrl.c`
**Purpose:** Generic internal control layer for pvrusb2, covering range checking, get/set dispatch, V4L2 flag exposure, and symbolic parsing/formatting for int/bool/enum/bitmask controls. **Key symbols/config:** `pvr2_ctrl_set_value()`, `pvr2_ctrl_set_mask_value()`, `pvr2_ctrl_sym_to_value()`, `pvr2_ctrl_value_to_sym()`, parser helpers `parse_token()`, `parse_tlist()`. **Deps/integration:** relies on per-control metadata in `cptr->info` and locking macros on `hdw->big_lock`; likely sits below sysfs/V4L2/debug interfaces. **Risks:** permissive text parsing falls back to `kstrtoint`; correctness depends heavily on externally provided callback tables and valid masks. **Study notes:** this is the main abstraction boundary between “control definitions” and “frontends that display/modify them”.
