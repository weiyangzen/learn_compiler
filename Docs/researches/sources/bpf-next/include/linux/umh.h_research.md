# Research: sources/bpf-next/include/linux/umh.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/umh.h`
Purpose: API for launching and controlling kernel usermode helpers. Core symbols are wait-mode flags (`UMH_NO_WAIT`, `UMH_WAIT_EXEC`, etc.), `struct subprocess_info`, `call_usermodehelper*()` APIs, helper-disabling depth enum, and read-lock helpers around global usermodehelper availability. Dependencies include workqueues, sysctl, credentials, and GFP allocation; integration touches firmware loading, hotplug helpers, and any kernel path that needs a userspace agent. Risks: helper execution is globally throttleable/disableable, async vs sync semantics matter, and callers using `setup/exec` must pair init/cleanup correctly.
