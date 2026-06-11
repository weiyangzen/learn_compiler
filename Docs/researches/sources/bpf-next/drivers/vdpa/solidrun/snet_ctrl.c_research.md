# Research: sources/bpf-next/drivers/vdpa/solidrun/snet_ctrl.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/solidrun/snet_ctrl.c`
Purpose: SolidRun control-plane transport between host driver and DPU firmware. It implements control-message send/ack and chunked data reads, including queue state retrieval and suspend/resume/destroy commands.

Important symbols/configuration: control opcodes include `DESTROY`, `READ_VQ_STATE`, `SUSPEND`, `RESUME`; `snet_ctrl_read_from_dpu()` is the chunked read protocol for config version 2+; `snet_send_ctrl_msg_old()` supports config version 1’s opcode-only mechanism; `ctrl_lock` plus `ctrl_spinlock` serialize the two-register command launch.

Dependencies/integration: depends on `struct snet`, BAR offsets from `snet_vdpa.h`, and DPU control register layout. `snet_main.c` uses these helpers for reset, suspend/resume, and VQ state readout.

Risks: config-version split means older devices cannot support arbitrary VQ state set; chunked reads rely on firmware clearing/set bits correctly; synchronization is subtle because the driver must update both ctrl and opcode registers atomically enough for firmware expectations.

Study notes: the protocol is state-machine based: wait for empty, program request, stream chunks until `in_process` clears, then wait for opcode register to clear as final completion.
