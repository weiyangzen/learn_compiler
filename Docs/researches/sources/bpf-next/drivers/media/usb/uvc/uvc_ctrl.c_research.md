# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_ctrl.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_ctrl.c`
- Purpose: full UVC control layer: static control descriptors/mappings, V4L2 control enumeration, get/set/transaction handling, dynamic XU support, event delivery, and resume-time restore.
- Important symbols/configuration: `uvc_ctrls[]` describes stock UVC controls; `uvc_ctrl_mappings[]` maps them to V4L2 IDs/types; helpers like `uvc_get_le_value()` / `uvc_set_le_value()` implement generic bitfield extraction/injection; `uvc_ctrl_begin()` and `__uvc_ctrl_commit()` provide transactional set/rollback; `MAX_QUERY_RETRIES` limits descriptor/cache retries.
- Dependencies: USB control transfers via `uvc_query_ctrl()`, V4L2 extended controls/events, UVC entity/chain structures, PM helpers, workqueues for async status events.
- Integration role: this is the policy bridge between raw UVC entities/selectors and userspace-facing V4L2 controls. It initializes control state per chain, validates access rules, emits events, and restores modified controls after reset-resume.
- Risks: large amount of device-quirk handling implies many non-compliant devices; compound controls require manual `copy_{to,from}_user()` and careful size handling; asynchronous controls hold PM references and per-handle ownership, so cleanup ordering matters; cache coherence between hardware and `uvc_data` is subtle.
- Study notes: useful reading order is `uvc_ctrls[]`/`uvc_ctrl_mappings[]`, then `uvc_find_control()`, then transaction path `uvc_ctrl_set()` -> `__uvc_ctrl_commit()`, then dynamic-XU path `uvc_xu_ctrl_query()` / `uvc_ctrl_add_mapping()`.
