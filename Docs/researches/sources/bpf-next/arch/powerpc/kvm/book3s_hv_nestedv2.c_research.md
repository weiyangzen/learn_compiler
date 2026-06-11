# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_nestedv2.c

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_nestedv2.c`
- Purpose: nestedv2 transport layer that serializes/deserializes KVM guest state to/from the L0 hypervisor using guest-state buffers and PAPR guest-create/run APIs.
- Important symbols/configuration: `__kvmhv_is_nestedv2` static key enables the mode; `config_msg_ops` negotiates run-buffer sizes; `vcpu_message_ops` maps many `KVMPPC_GSID_*` elements to `vcpu->arch` and `vcore` fields; `kvmhv_nestedv2_mark_dirty/cached_reload/flush_vcpu/parse_output` provide the sync protocol.
- Dependencies: `guest-state-buffer.h` APIs (`gsb`, `gsm`, parser/bitmap helpers), PAPR `plpar_guest_create_vcpu`, GSID enums/flags, and the accessor macros from `book3s_hv.h`.
- Integration role: replaces ad hoc nested state sharing with a typed state-buffer protocol. Dirty tracking from accessors determines what the L1 host must push before `H_GUEST_RUN_VCPU`; parse/reload paths pull back changed state from L0.
- Risks: correctness depends on GSID-to-field coverage and wide vs thread-local flag selection. Missing a field in `fill_info`/`refresh_info` or bypassing dirty marks causes stale state across privilege levels. Several fields are intentionally filtered or synthesized (`AMOR`, `LOGICAL_PVR`).
- Study notes: the file is mostly serialization tables. Compare `gs_msg_ops_vcpu_fill_info()` and `gs_msg_ops_vcpu_refresh_info()` as a pair; asymmetries are likely intentional and worth checking first.
