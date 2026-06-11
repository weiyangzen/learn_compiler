# Research: sources/bpf-next/drivers/soc/qcom/rmtfs_mem.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rmtfs_mem.c`
- Purpose: exposes reserved memory used by Qualcomm remote filesystem clients as character devices, optionally reassigning the memory to additional VMIDs through SCM.
- Important symbols/configuration: `struct qcom_rmtfs_mem` stores mapped base, physical range, client ID, cdev, and current SCM permission bitmap. Sysfs attributes expose physical address, size, and client ID. DT uses reserved-memory, `qcom,client-id`, optional `qcom,use-guard-pages`, and optional `qcom,vmid`.
- Dependencies: char-device core, reserved-memory lookup, `devm_memremap(..., MEMREMAP_WC)`, SCM memory assignment APIs, and user copy helpers.
- Integration role: gives userspace or cooperating components direct access to modem/rmtfs shared memory slices.
- Risks: read/write/mmap expose raw shared memory with minimal policy; correctness/security depends on DT ownership and SCM permissions. Pointer arithmetic on `void *base` relies on GNU C semantics common in kernel code.
- Study notes: guard-page support trims first/last 4 KiB before exposure. SCM reassignment grants RW to HLOS plus listed VMIDs and is reverted on remove if `perms` was set.
