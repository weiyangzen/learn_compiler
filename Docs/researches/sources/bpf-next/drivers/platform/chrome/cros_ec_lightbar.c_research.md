# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_lightbar.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_lightbar.c`
Userspace sysfs interface for Chromebook Pixel lightbar control. It rate-limits EC commands, discovers lightbar version/capabilities, exposes brightness/RGB/sequence/program attributes, and optionally hands control back to firmware during suspend/resume. Important symbols are `lb_throttle()`, `alloc_lightbar_cmd_msg()`, `get_lightbar_version()`, and the sysfs store/show handlers. It integrates on top of the EC feature device and the EC host-command API. Risks/study notes: `userspace_control`, `has_manual_suspend`, and `lb_version` are file-global rather than per device; the `program` sysfs path pushes raw buffer bytes through a text-oriented sysfs interface.
