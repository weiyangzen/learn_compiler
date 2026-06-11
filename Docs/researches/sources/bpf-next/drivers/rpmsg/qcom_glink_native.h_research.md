# Research: sources/bpf-next/drivers/rpmsg/qcom_glink_native.h

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/rpmsg/qcom_glink_native.h`
- Purpose: public transport-facing API for GLINK native core plus FIFO pipe abstraction.
- Key symbols: feature bits (`GLINK_FEATURE_INTENT_REUSE`, `...MIGRATION`, `...TRACER_PKT`), `struct qcom_glink_pipe` callbacks for FIFO operations, and exported probe/remove/rx entry points.
- Dependencies/integration: included by concrete GLINK frontends that provide RX/TX pipes and call into native core.
- Risks/study notes: header intentionally hides channel internals; backends must satisfy FIFO semantics assumed by the core, especially `avail/peek/advance/write/kick` behavior under concurrent RX/TX.
