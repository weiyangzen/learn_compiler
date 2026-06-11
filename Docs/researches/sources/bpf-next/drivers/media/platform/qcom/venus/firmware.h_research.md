# Research: sources/bpf-next/drivers/media/platform/qcom/venus/firmware.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/firmware.h`
- Purpose: firmware lifecycle interface plus small suspend/resume wrappers over `venus_set_hw_state()`.
- Important symbols: declarations for init/deinit/check/cfg/boot/shutdown and inline helpers `venus_set_hw_state_suspend()` / `venus_set_hw_state_resume()`.
- Dependencies/integration: consumed by probe, PM, and recovery code; this header is the narrow public surface of `firmware.c`.
- Risks/study notes: almost all semantics are hidden in the C file, so study call ordering in `core.c` to understand when each hook is valid.
