# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-smn.h

Source group: `group-002389-366a1cd61207`
Grouped report: `Docs/researches/groups/group-002389-366a1cd61207_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-smn.h`
- Purpose: thin compatibility header for AMD SMN register access used by some PCI/XPCS paths.
- Important symbols: conditional declarations of `amd_smn_write` and `amd_smn_read`; fallback stubs return `-ENODEV` when `CONFIG_AMD_NB` is not enabled.
- Dependencies/config: gated entirely by `CONFIG_AMD_NB`; includes `<asm/amd/nb.h>` when available.
- Integration role: lets the PCI driver compile against optional SMN support while degrading gracefully on builds without AMD northbridge support.
- Risks: callers must handle `-ENODEV`; otherwise XPCS-v3 access on unsupported builds would fail at runtime.
- Study notes: there is no local logic beyond compile-time fallback, so behavior is defined by the external AMD NB implementation when enabled.
