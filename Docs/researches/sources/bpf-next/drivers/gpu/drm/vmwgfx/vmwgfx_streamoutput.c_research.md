# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_streamoutput.c

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_streamoutput.c`
- Purpose: command-buffer-managed DX stream-output resource support, including MOB attach/detach, cotable membership, lookup/add/remove, and commit-state transitions.
- Important symbols: `struct vmw_dx_streamoutput`, `vmw_dx_streamoutput_unscrub()`, `vmw_dx_streamoutput_scrub()`, `vmw_dx_streamoutput_bind()/unbind()`, `vmw_dx_streamoutput_commit_notify()`, `vmw_dx_streamoutput_add()/remove()/lookup()`, `vmw_dx_streamoutput_set_size()`.
- Dependencies/integration: uses vmwgfx resource core, command-buffer resource manager, cotables, binding mutex, TTM validate buffers, and `SVGA_3D_CMD_DX_BIND_STREAMOUTPUT`; integrates with context-owned cotable resources and execbuf fencing.
- Risks/study notes: `committed` and `cotable_head` jointly encode residency/attachment state; scrub/unscrub require `binding_mutex`; unbind assumes MOB placement and fences the BO after unbinding, so ordering bugs here would risk stale host bindings or unfenced memory reuse.
