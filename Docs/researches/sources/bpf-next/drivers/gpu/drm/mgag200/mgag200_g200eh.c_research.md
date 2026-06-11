# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200eh.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_g200eh.c`
Purpose: adds G200EH-specific register defaults and PLL programming with lock detection. Important symbols: `mgag200_g200eh_init_registers()`, `mgag200_g200eh_pixpllc_atomic_check()`, `mgag200_g200eh_pixpllc_atomic_update()`, pipeline init, and `mgag200_g200eh_device_create()`. Dependencies/integration: reuses shared mode helpers but uses BMC-aware VGA output. Risks/study notes: PLL update is a retry loop with repeated power-down/reprogram/select/wait sequences and magic delays; failure to lock is not surfaced explicitly beyond exhausting retries.
