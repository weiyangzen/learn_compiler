# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_heartbeat.h`
Purpose/role: heartbeat public interface and state container. Important symbols: timer defaults/minimums, `ADF_CFG_HB_COUNT_THRESHOLD`, `enum adf_device_heartbeat_status`, `struct hb_cnt_pair`, and `struct adf_heartbeat` with DMA and debugfs state.
Dependencies/integration: used by core init/start paths, debugfs, and fault injection; most APIs are compiled out to stubs when `CONFIG_DEBUG_FS` is disabled. Risks/study notes: build-time gating changes behavior substantially, because heartbeat setup/status helpers become no-ops outside debugfs builds; consumers must tolerate that.
