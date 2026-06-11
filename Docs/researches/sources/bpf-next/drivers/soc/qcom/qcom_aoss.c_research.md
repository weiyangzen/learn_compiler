# Research: sources/bpf-next/drivers/soc/qcom/qcom_aoss.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/qcom_aoss.c`
- Purpose: Qualcomm AOSS QMP platform driver. It opens a mailbox-backed shared-memory protocol to the Always-On Subsystem, exposes `qmp_send()`/`qmp_get()` APIs, registers a QDSS clock proxy, thermal cooling devices, and debugfs knobs.
- Important symbols/configuration: `struct qmp` owns mapped message RAM, mailbox channel, waitqueue, tx mutex, clock hw, cooling devices, and debugfs dentries. Handshake offsets (`QMP_DESC_*`), protocol constants (`QMP_MAGIC`, `QMP_VERSION`, `QMP_STATE_UP/DOWN`), and fixed message size (`QMP_MSG_LEN=64`) define the ABI with firmware.
- Dependencies: mailbox framework, platform resources, DT `qcom,qmp` phandle consumers, thermal cooling registration, common clock provider, debugfs, and tracepoints from `trace-aoss.h`.
- Integration role: provides a reusable transport for other Qualcomm drivers, notably via exported `qmp_send()`, `qmp_get()`, `qmp_put()`. `qcom_stats.c` uses the same API for DDR stats sync on newer SoCs.
- Risks: hard-coded 64-byte message buffer silently limits formatted commands; handshake/open is timeout-based and assumes firmware register semantics; `qmp_cooling_devices_remove()` unconditionally iterates `QMP_NUM_COOLING_RESOURCES`, so cleanup depends on prior successful allocation/registration discipline.
- Study notes: the protocol is “length at offset, payload at offset+4”, acked by remote clearing the length word to zero. Debugfs commands are thin wrappers over textual QMP requests, useful for seeing the command vocabulary firmware expects.
