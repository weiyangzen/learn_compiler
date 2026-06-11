# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/workarounds.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/workarounds.h`
Collects hardware workaround predicates keyed by NIC family/revision and Solarflare bug IDs. The file mostly offers simple macros like `EFX_WORKAROUND_SIENA()` and `EFX_WORKAROUND_17213`, plus one EF10-specific accessor macro for timer moderation behavior. Integration is lightweight but pervasive: other code can gate special handling without repeating revision checks. Study note: only the EF10 timer macro reaches into private NIC data; the Siena/10G cases are pure revision booleans.
