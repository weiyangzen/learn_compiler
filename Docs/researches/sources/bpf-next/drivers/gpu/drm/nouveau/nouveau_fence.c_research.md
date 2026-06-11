# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.c

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_fence.c`
Implements Nouveau’s DMA-fence integration for GPU channels. It supports both legacy polling waits and uevent-backed signaling, manages per-channel fence contexts, emits fences onto hardware channels, waits/synchronizes, and tears down pending fence state on channel death.

Key symbols: `struct nouveau_fence_chan` operations are consumed through `emit`, `sync`, `read`; `nouveau_fence_emit()`, `nouveau_fence_wait()`, `nouveau_fence_sync()`, and `nouveau_fence_context_*()` are the main APIs. Two `dma_fence_ops` variants exist: legacy and uevent-backed, selected by `nouveau_fence_priv->uevent`.

Dependencies include Linux `dma_fence`, NVIF events, Nouveau channels, and hardware-specific fence backend creation in other files. Integration role is cross-cutting: GEM pushbuf submission, EXEC jobs, deferred VMA cleanup, suspend/resume, and DMEM migration all rely on this synchronization layer.

Risks/study notes: RCU is used for `fence->channel`, so lifetime rules are nontrivial. `nouveau_fence_sync()` contains performance-sensitive reservation walking logic and tries to convert local waits into hardware sync where possible. Uevent signaling toggles `notify_ref` and `nvif_event_allow/block`, so event leaks or missed decrements would be high-value bugs to inspect.
