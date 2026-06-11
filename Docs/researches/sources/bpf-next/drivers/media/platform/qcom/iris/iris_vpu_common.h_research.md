# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.h

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.h`
- Purpose: public interface for shared Iris VPU control code and the per-platform `vpu_ops` dispatch table.
- Important symbols: `struct vpu_ops` with hooks for power, boot-register programming, frequency calculation, and HW mode selection; extern declarations for `iris_vpu{2,3,33,35,4x}_ops`.
- Dependencies/integration: ties `iris_core`/`iris_inst` users to platform-specific implementations selected from `iris_platform_data`; this header is the ABI between generic Iris flow control and SoC-specific VPU backends.
- Risks/study notes: the contract is strongly order-dependent at runtime even though the header cannot enforce sequencing; when reading platform ops implementations, map each function pointer back to the shared call sites in `iris_vpu_common.c`.
