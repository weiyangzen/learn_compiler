# Research: sources/bpf-next/sound/soc/intel/avs/cnl.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/cnl.c`
Purpose: Cannon Lake style DSP interrupt backend, mainly IPC response/ack handling. Key logic is `avs_cnl_ipc_interrupt()`, which clears host busy/done bits, handles host-request acks, processes DSP responses via `avs_dsp_process_response()`, and acknowledges DSP-originated messages with platform-specific HIPC registers. Dependencies are the platform `avs_spec->hipc` layout, message parser types, and generic DSP ops. Integration role: provides `avs_cnl_dsp_ops`, reused by later IMR-based platforms for IPC and debug behaviors. Risks/study notes: the response/ack sequence is hardware-order sensitive; the extra read-poll on `HIPCTDA_DONE` shows this path is vulnerable to clock-gating propagation delays.
