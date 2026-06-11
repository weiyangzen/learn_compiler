# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_admin.c`
Admin mailbox transport and command library. It allocates coherent request/constant-table buffers, programs admin mailbox CSRs from `get_admin_info()`, sends synchronous per-AE admin commands with polling, and provides higher-level helpers for firmware init, PM config, heartbeat timer sync, DC capability discovery, RL control, telemetry layout, CNV stats, and anti-rollback SVN queries/commit. Dependencies include admin firmware message structs, heartbeat/config helpers, anti-rollback constants, and hardware-specific admin AE masks/CSR offsets. Integration role: almost all post-firmware initialization and runtime control flows through this file. Risks/study notes: admin messaging is serialized by a mutex and polled with fixed 5s timeout; some features target `admin_ae_mask`, others all service AEs; `const_tab` is embedded firmware configuration data and therefore ABI-sensitive.
