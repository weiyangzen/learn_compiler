# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mmu_up_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mmu_up_regs.h`
- Compact auto-generated register map for the `MMU_UP` block, exposing top-level MMU enablement, ordering, feature flags, memory sizing/scrambling, interrupt/error capture, credits, and bypass controls.
- Key symbols are `MMU_ENABLE`, `FEATURE_ENABLE`, `FORCE_ORDERING`, `VA_ORDERING_MASK_*`, `LOG2_DDR_SIZE`, `SCRAMBLER`, and `MMU_BYPASS`, which together define translation behavior and memory-access policy.
- Fault handling is explicit: `SPI_MASK/CAUSE`, `PAGE_ERROR_CAPTURE(_VA)`, `ACCESS_ERROR_CAPTURE(_VA)`, and the clear/mask registers provide the observable interface for MMU-related interrupts and captured bad addresses.
- `SLICE_CREDIT`, `PIPE_CREDIT`, and `RAZWI_*` validity/ID registers suggest this block also tracks flow control and special read/write-side conditions, not just address translation.
- Risks and study notes: MMU enable/bypass state is safety-critical, and the ordering masks are split across multiple registers; any caller composing these values needs exact bit-level handling from companion masks or spec text not present here.
