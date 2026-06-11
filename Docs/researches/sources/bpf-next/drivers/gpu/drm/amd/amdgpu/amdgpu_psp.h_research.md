# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.h

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.h`
- Purpose: PSP public definitions, per-TA context structures, firmware/ring/TMR constants, runtime DB schemas, and the function-pointer interface for ASIC-specific PSP backends.
- Important symbols: `struct psp_funcs` is the hardware abstraction surface; `struct psp_context` aggregates firmware blobs, BO-backed buffers, TA contexts, mutexes, flags, and upgrade state; `struct ta_context`/`ta_mem_context`/specialized XGMI/RAS contexts define TA session state.
- Configuration/constants: fixed buffer sizes (`PSP_FENCE_BUFFER_SIZE`, `PSP_CMD_BUFFER_SIZE`, `PSP_1_MEG`), TMR sizing/alignment, bootloader command IDs, ring types, register-program IDs, runtime DB offsets/cookies, and shared-memory sizes for each TA.
- Dependencies: TA interface headers (`ta_xgmi_if.h`, `ta_ras_if.h`, `ta_rap_if.h`, `ta_secureDisplay_if.h`), PSP gfx interface, AMDGPU core definitions.
- Integration role: this is the contract used by PSP backend implementations and all PSP consumers. The many `#define` wrappers centralize indirect calls into `psp->funcs`.
- Risks: struct layout stability matters because many files directly reach into nested TA/shared-buffer fields. The wrapper macros assume `psp->funcs` or `psp->ta_funcs` are set correctly; misuse becomes null dereference or wrong backend calls.
- Study notes: the header explains the runtime database format and memory-training state machine better than the `.c` file; those comments are useful when tracing boot-time training and SCPM/boot-config reads.
