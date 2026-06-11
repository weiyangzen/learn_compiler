# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_device.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_device.c`
Purpose: core hardware bring-up/teardown and runtime PM for the Lima GPU device. Key symbols: `lima_ip_desc[]` maps logical IPs to offsets/IRQs/init ops per GPU generation; clock/regulator helpers; `lima_init_ip()` and per-IP resume/suspend dispatch; GP/PP pipe assembly; `lima_device_init/fini/resume/suspend`. Dependencies: platform resources, clocks/reset/regulator, DMA, VM creation, all IP modules, and scheduler pipe helpers. Integration role: central orchestrator that discovers hardware blocks, maps base MMIO, allocates DLBU backing memory for Mali-450, wires pipes to processors/MMUs/L2 caches, and coordinates PM ordering. Risks/study notes: optional vs required IP handling is encoded in `lima_ip_desc`; init error unwinding is nontrivial. Resume enables clocks before regulators, then resumes IPs, then devfreq; suspend checks that no scheduler credits are active before powering down.
