# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.h

Source group: `group-002786-fb9130f7c6bd`
Grouped report: `Docs/researches/groups/group-002786-fb9130f7c6bd_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/tracepoint.h`
- Purpose: trace event declarations for `brcmfmac`, with no-op fallbacks when `CONFIG_BRCM_TRACING` is disabled.
- Important symbols/configuration: defines trace system `brcmfmac`; events include `brcmf_err`, `brcmf_dbg`, `brcmf_hexdump`, `brcmf_bcdchdr`, and `brcmf_sdpcm_hdr`. The disabled-tracing path rewrites `TRACE_EVENT` and related macros into empty inline stubs so call sites compile away cleanly.
- Integration role: gives debug/logging code in transport and protocol layers a stable instrumentation surface without hard dependency on tracing being enabled. `trace_brcmf_sdpcm_hdr()` is especially relevant to SDIO framing inspection.
- Dependencies: Linux tracepoint infrastructure, `va_format`, and `trace/define_trace.h` inclusion discipline. It also expects `SDPCM_RX/TX/GLOM` constants, defining local fallbacks if absent.
- Risks: trace event field layouts are part of the tracing ABI for analysis tools; changing them would affect userspace decoders. The `__dynamic_array` lengths derive from runtime values, so event producers must pass sane buffers.
- Study notes: this header shows what the driver authors consider important observability points: errors, debug strings, raw hexdumps, BCDC headers, and SDPCM headers.
