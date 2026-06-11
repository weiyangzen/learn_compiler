# Research: sources/bpf-next/sound/soc/intel/avs/avs.h

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/avs/avs.h`
- Purpose: Core private header for the AVS driver family.
- Important symbols: `struct avs_dsp_ops`, `struct avs_spec`, `struct avs_dev`, `struct avs_ipc_msg`, `struct avs_ipc`, helper macro `avs_dsp_op()`, and a large set of prototypes for DSP control, IPC, firmware loading, topology/module management, and component registration.
- Dependencies: Includes HDA, firmware, device, and AVS internal protocol/register headers. This is the central type contract for all AVS source files.
- Integration role: Defines the AVS architecture: one `avs_dev` wraps HDA bus state, firmware/runtime metadata, IPC state, topology/path/component lists, and platform-specific `avs_spec` with `avs_dsp_ops`.
- Risks: Large shared state with mixed mutex/spinlock/completion domains; D0ix and recovery fields indicate substantial concurrency complexity. Error-normalization macro `AVS_IPC_RET()` must be applied correctly by callers.
- Study notes: Compared with SST, AVS is more explicitly layered: platform spec + common IPC object + module/pipeline/resource managers. `avs_dsp_ops` is the key abstraction boundary.
