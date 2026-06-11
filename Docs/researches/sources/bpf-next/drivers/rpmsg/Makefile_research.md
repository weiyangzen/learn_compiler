# Research: sources/bpf-next/drivers/rpmsg/Makefile

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/rpmsg/Makefile`
- Purpose: build wiring for RPMsg core, control/char devices, and transport backends.
- Key symbols/config: `qcom_glink.o` is composed from `qcom_glink_native.o` and `qcom_glink_ssr.o`; `CFLAGS_qcom_glink_native.o := -I$(src)` exposes local headers for trace/native code.
- Dependencies/integration: object composition mirrors transport layering; core bus is always `rpmsg_core.o` when `CONFIG_RPMSG`.
- Risks/study notes: GLINK native code is shared by multiple frontends (`rpm`, `smem`) through the composite object.
