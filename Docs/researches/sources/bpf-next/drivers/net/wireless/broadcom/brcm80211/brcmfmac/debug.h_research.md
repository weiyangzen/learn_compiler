# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.h

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.h`
- Purpose: logging/debug API, debug bit definitions, and debug-only helper declarations.
- Important symbols: per-subsystem message bitmasks, `brcmf_err`, `bphy_err`, `brcmf_dbg`, `brcmf_info`, and conditional exports for debugfs/memdump helpers.
- Dependencies: `__brcmf_err()`/`__brcmf_dbg()` implementations live in `common.c`; trace hooks like `trace_brcmf_hexdump` are expected elsewhere.
- Integration role: all visible source files use this header for consistent logging, tracing, and conditional compilation behavior.
- Risks/study notes: `brcmf_info` becomes `brcmf_err` under debug/tracing builds, so message severity is intentionally distorted for visibility.
