# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.h

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_priv.h`
- Internal shared header defining register layouts, hardware constants, common/slave/private structs, debug macros, XDP metadata layout, and the exported helper surface used across the CPSW implementation files.
- Important symbols/configuration: version IDs `CPSW_VERSION_{1..4}`, offsets for v1/v2 blocks, queue/packet constants, `struct cpsw_common`, `struct cpsw_priv`, `struct cpsw_slave`, `CPSW_XMETA_OFFSET`, XDP handle tagging helpers, and all shared function prototypes.
- Integration/risk notes: the header bakes in classic CPSW assumptions such as `CPSW_SLAVE_PORTS_NUM == 2`, `CPSW_ALE_PORTS_NUM == 3`, and `CPSW_MAX_QUEUES == 8`. Many files depend on these constants matching hardware reality, so this header is the best place to study model assumptions before touching behavior.
