# Research: sources/bpf-next/drivers/rpmsg/Kconfig

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/rpmsg/Kconfig`
- Purpose: RPMsg subsystem Kconfig for core bus and transport/device drivers.
- Key symbols/config: `RPMSG` core, `RPMSG_CHAR`, `RPMSG_CTRL`, `RPMSG_NS`, MediaTek SCP, Qualcomm GLINK/SMD, and virtio transports; several symbols auto-select `RPMSG`.
- Dependencies/integration: defines the feature surface exposed by `drivers/rpmsg/*`; Qualcomm GLINK has an internal hidden umbrella `RPMSG_QCOM_GLINK`.
- Risks/study notes: `RPMSG_CTRL` depends on `RPMSG_CHAR` being enabled or absent; transport symbols encode external subsystem dependencies like `MAILBOX`, `QCOM_SMEM`, `VIRTIO`.
