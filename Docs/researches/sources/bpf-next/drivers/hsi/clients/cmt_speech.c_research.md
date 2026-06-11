# Research: sources/bpf-next/drivers/hsi/clients/cmt_speech.c

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/clients/cmt_speech.c`
Purpose: userspace-facing HSI speech transport driver for Nokia modem speech channels. It exposes a misc char device `cmt_speech`, allocates an mmap control/data page, queues control/data notifications, and drives asynchronous HSI transfers over named channels `"speech-control"` and `"speech-data"`.

Important symbols/configuration: global singleton `cs_char_data`; runtime objects `struct cs_char` and `struct cs_hsi_iface`; command/data state bits `SSI_CHANNEL_STATE_*`; queue helpers `cs_notify*`, `cs_pop_entry`; HSI lifecycle `cs_hsi_start`, `cs_hsi_stop`, `cs_hsi_buf_config`; async completion/error handlers for control/data reads and writes; userspace file ops `cs_char_read`, `cs_char_write`, `cs_char_ioctl`, `cs_char_mmap`; PM QoS use during configured data transfers via `cpu_latency_qos_*`.

Dependencies: HSI core APIs (`hsi_alloc_msg`, `hsi_async_read/write`, `hsi_claim_port`, `hsi_release_port`), SSI protocol helper hooks (`ssip_slave_*`), userspace ABI headers `linux/hsi/ssi_protocol.h` and `linux/hsi/cs-protocol.h`, miscdevice/file/mmap/waitqueue infrastructure.

Integration role: acts as a protocol-specific bridge between userspace and the HSI speech transport. It is not a tty-like stream; userspace exchanges 32-bit commands/events and shared-memory buffer configuration, while the driver performs asynchronous DMA-like transfers into the mapped page and notifies readiness via poll/read/fasync.

Risks: the design is singleton/global rather than per-device, so multi-instance support is effectively absent; many operations depend on precise state transitions (`iface_state`, `control_state`, `data_state`) under spinlocks and bottom-half disabling; `mmap` exposes one kernel page directly via `virt_to_page`, so buffer layout validation in `check_buf_params` is security-critical; queue overruns are intentionally lossy for data indications; teardown depends on `hsi_release_port()` flushing outstanding messages.

Study notes: read around the three planes separately: 1. char-device ABI, 2. control-channel command flow, 3. data-channel shared-memory flow. The real protocol ABI is in the external `cs-protocol.h`, but this file shows how the kernel side schedules and signals it.
