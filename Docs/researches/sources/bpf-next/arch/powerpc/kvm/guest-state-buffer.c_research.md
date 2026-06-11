# Research: sources/bpf-next/arch/powerpc/kvm/guest-state-buffer.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/guest-state-buffer.c`
- Purpose: guest state buffer/message utility layer for serializing/deserializing hypervisor guest-state elements, indexing them by ID, and issuing `H_GUEST_{SET,GET}_STATE` hypercalls.
- Important symbols/config: `kvmppc_gsb_new/free/put`, `__kvmppc_gse_put`, `kvmppc_gse_parse`, `kvmppc_gsid_*` classification/type/size/mask helpers, bitmap/parser helpers, and `kvmppc_gsm_*` message wrapper APIs. Endianness is explicit through `cpu_to_be*`.
- Dependencies: relies on guest-state ID ranges/types/macros and `plpar_guest_set_state()` / `plpar_guest_get_state()`.
- Integration role: this is an internal serialization protocol layer between KVM and pseries-style guest state hypercalls.
- Risks: `kvmppc_gsb_put()` does not capacity-check; callers must use higher-level checked helpers. `kvmppc_gsm_refresh_info()` validates `fill_info` presence but then calls `refresh_info`, which looks inconsistent and worth verification.
- Study notes: the flatten/unflatten mapping is central; it converts sparse ID namespaces into compact parser/bitmap indices.
