# Research: sources/bpf-next/drivers/usb/gadget/legacy/zero.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/zero.c`
- Purpose: “Gadget Zero” test driver exposing source/sink and loopback configurations for gadget-stack validation and remote-wakeup/OTG testing.
- Important symbols/config: module params cover config order (`loopdefault`), autoresume behavior, and `gzero_options` for bulk/iso queueing and packet sizing; two functions are instantiated, `"SourceSink"` and `"Loopback"`, each in its own configuration.
- Dependencies/integration: depends on `g_zero.h` function-option structs `f_ss_opts` and `f_lb_opts`; `zero_bind()` creates both function instances, copies module options into them, optionally builds OTG descriptors, and registers both configurations.
- Risks: suspend/resume timer logic (`autoresume_timer`) can actively wake the host and changes config wakeup attributes; two configurations share global function pointers and are added in configurable order, so host behavior can vary with `loopdefault`.
- Study notes: read `zero_bind()` for setup and `zero_suspend()`/`zero_autoresume()` for remote-wakeup test behavior; this is a good reference for multi-configuration composite structure.
