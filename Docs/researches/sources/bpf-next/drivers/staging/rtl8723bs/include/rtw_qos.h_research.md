# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_qos.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_qos.h`
- Purpose/role: minimal QoS state holder with `struct qos_priv { unsigned int qos_option; }`.
- Risks/study: intentionally tiny, but it is threaded through MLME/STA state, so replacing it with richer state would ripple widely. Current semantics are opaque bitmask-only.
