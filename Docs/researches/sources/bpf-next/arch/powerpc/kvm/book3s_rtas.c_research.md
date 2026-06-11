# Research: sources/bpf-next/arch/powerpc/kvm/book3s_rtas.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_rtas.c`
- Purpose: RTAS token registration and in-kernel dispatch for a small set of RTAS calls, mainly interrupt-controller operations.
- Important symbols/config: per-VM token registry (`struct rtas_token_definition`), static handler table for `ibm,set-xive`, `ibm,get-xive`, `ibm,int-off`, `ibm,int-on`, ioctl entry `kvm_vm_ioctl_rtas_define_token()`, and runtime dispatcher `kvmppc_rtas_hcall()`. Most functionality is conditional on `CONFIG_KVM_XICS`.
- Dependencies/integration: bridges guest RTAS argument blocks in guest memory to KVM XICS/XIVE helpers, under `kvm->arch.rtas_token_lock`. It reads/writes the guest RTAS argument struct with `kvm_read_guest`/`kvm_write_guest`.
- Risks: malformed `nargs/nret` or bogus guest pointers are treated as fatal-to-userspace errors because KVM cannot safely return failure into the guest RTAS buffer. Token matching is name-based and bounded by the fixed ioctl struct name size.
- Study notes: RTAS token definition is separate from hcall enablement. The actual RTAS hcall path only works if userspace first maps the token name to a numeric token.
