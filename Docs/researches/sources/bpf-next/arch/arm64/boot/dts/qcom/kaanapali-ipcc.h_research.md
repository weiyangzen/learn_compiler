# Research: sources/bpf-next/arch/arm64/boot/dts/qcom/kaanapali-ipcc.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/qcom/kaanapali-ipcc.h`
Purpose: same class of binding as `glymur-ipcc.h`, but for the Kaanapali platform. It maps physical clients, compute-domain channels, peripheral channels, and fence IDs.

Important symbols/configuration: `IPCC_MPROC_*`, `IPCC_COMPUTE_L0_*`, `IPCC_COMPUTE_L1_*`, `IPCC_PERIPH_*`, and `IPCC_FENCE_*`. Compared with Glymur, this platform exposes DCP/CAM/CAM1 and a distinct fence namespace used for synchronization signaling.

Risks/study notes: there is a visible aliasing-looking detail where `IPCC_FENCE_CVP` and `IPCC_FENCE_CAM` are both `8`; that may be intentional hardware multiplexing, but it is the main value to scrutinize in downstream use. As with any binding header, correctness depends on exact numeric parity with firmware/hardware.
