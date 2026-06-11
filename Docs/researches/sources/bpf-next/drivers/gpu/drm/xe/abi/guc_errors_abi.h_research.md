# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_errors_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_errors_abi.h`
Enumerates GuC response/error codes plus load-status and BootROM status codes. Important enums are `xe_guc_response`, `xe_guc_load_status`, and `xe_bootrom_load_status`; this file is pure constant definition with no direct includes. Its role is decoding firmware failures and boot/load state in logs or response handlers; main risk is treating these as stable errno-like values when they are firmware ABI values with subsystem-specific meaning.
