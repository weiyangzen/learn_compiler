# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5_mss.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_mss.c`
- Purpose: Self-authenticating Qualcomm modem subsystem loader. It handles two-stage boot: MBA firmware first, then authenticated MPSS image loading via the RMB interface.
- Important symbols/configuration: `struct rproc_hexagon_res` is the large SoC capability table controlling supplies, clock names, proxy PDs, reset style, memory-protection requirements, MBA log support, qaccept/ext-control registers, and QDSP version. `struct q6v5` stores all runtime resources. Key flows are `q6v5_load()` for MBA placement, `q6v5_mba_load()` for power/reset/resource bring-up and MBA boot, `q6v5_mpss_load()` for MDT metadata and segment authentication, and `q6v5_mba_reclaim()` for shutdown/recovery cleanup. Memory ownership transfers are explicit through `q6v5_xfer_mem_ownership()` and SCM VM permissions.
- Dependencies: Remoteproc core, Qualcomm SCM/PAS/memory-assignment APIs, devcoredump, DMA metadata buffers, regmap/syscon, PM domains, regulators, clocks, reserved memory, GLINK/SMD/PDM/SSR/sysmon subdevices.
- Integration role: This is the most complex Qualcomm remoteproc path here. It is the modem-specific platform driver that wraps security/authentication, hypervisor ownership changes, power sequencing, and dump-segment extraction on top of the common `qcom_q6v5` stop/start signaling.
- Risks and study notes: The boot/reset code is heavily version-specific and register-sequence-sensitive. Failures can leave memory ownership or clocks/PD votes in a bad state; many error paths attempt reclamation but log that the system “may become unstable” on SCM failures. Dump collection may temporarily reboot/reload MBA to unlock memory. Q-channel and halt-port teardown logic is another hardware-specific failure surface.
