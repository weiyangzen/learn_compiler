# Research: sources/bpf-next/arch/x86/include/asm/vmware.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/vmware.h`
Purpose: defines VMware hypercall ABI and inline call helpers for low-bandwidth and high-bandwidth hypercalls, including TDX-guest special handling. Important symbols: ABI constants (`VMWARE_HYPERVISOR_MAGIC`, ports, flags, command IDs), slow/TDX fallback declarations, the `VMWARE_HYPERCALL` alternative-patched instruction sequence, `vmware_hypercall{1,3,4,5,6,7}()`, and HB helpers `vmware_hypercall_hb_out/in()`. Dependencies: CPU feature bits, alternatives patching, stringify helpers, unwind annotations, and TDX feature detection. Integration role: common x86 interface used by VMware guest support code to issue hypervisor calls without duplicating fragile asm. Risks: register conventions differ between legacy LB, TDX LB, and HB paths; helpers also special-case boot-before-alternatives and avoid HB on encrypted-memory guests. Study note: the code path selection order matters: TDX first, then pre-alternatives slow path, then fast patched asm.
