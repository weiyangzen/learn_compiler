# Research: sources/bpf-next/arch/powerpc/include/asm/guest-state-buffer.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/guest-state-buffer.h`
- Purpose: serialization/deserialization framework for PAPR guest state buffers used by guest-management hypercalls.
- Important symbols: large Guest State ID namespace `KVMPPC_GSID_*`; element-class/type/flag enums; serialized structs `kvmppc_gs_header` and `kvmppc_gs_elem`; container types `kvmppc_gs_buff`, `kvmppc_gs_bitmap`, `kvmppc_gs_parser`, `kvmppc_gs_msg`, `kvmppc_gs_msg_ops`; extensive helpers for buffer reset/iteration, typed put/get, bitmap iteration, parser lookup, and send/receive flows.
- Dependencies/integration: depends on hypercall/plpar wrappers, endian helpers, `bitmap_*`, physical address conversion `__pa`, VSX-specific vector layout offsets, and send/recv helpers `kvmppc_gsb_send()` / `kvmppc_gsb_recv()`.
- Risks/study notes: this is an ABI-heavy header. ID ranges are manually partitioned and many helper masks/sizes derive from `kvmppc_gsid_*` metadata functions; serialization correctness depends on those hidden implementations. `kvmppc_gse_get_vector128()` warns on size mismatch but still continues, so callers must treat malformed buffers carefully.
