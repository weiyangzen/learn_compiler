# Research: sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.c

Source group: `group-001694-5f326b64cd53`
Grouped report: `Docs/researches/groups/group-001694-5f326b64cd53_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/pxp/intel_pxp_tee.c`
- Purpose: legacy/MEI-backed transport for PXP control and streaming messages, plus Linux component bind/unbind integration.
- Important symbols: `intel_pxp_tee_io_message()`, `intel_pxp_tee_stream_message()`, component bind/unbind ops, `alloc_streaming_command()`, `intel_pxp_tee_component_init/fini()`, and arb-session TEE commands.
- Dependencies/integration: depends on `i915_pxp_component` ops (`send/recv/gsc_command`), component framework, LMEM object allocation for dGPU streaming commands, runtime PM during bind, and optional HuC load via GSC after binding.
- Risks: component binding is asynchronous; many paths recheck `pxp_component` under `tee_mutex`. Stream-message path assumes single-page command buffers. Invalidation command retries up to three times because firmware/GT coherency is considered critical.
- Study notes: `device_link_add()` is used when `HAS_HECI_PXP(i915)` is false to enforce PM ordering. Full HW init on bind only happens if runtime PM indicates device is currently awake.
