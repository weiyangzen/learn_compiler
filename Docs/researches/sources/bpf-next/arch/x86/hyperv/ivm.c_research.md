# Research: sources/bpf-next/arch/x86/hyperv/ivm.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/ivm.c`
- Purpose: Hyper-V isolation-VM support spanning SNP/TDX/paravisor MSR mediation, GHCB-based hypercalls, AP startup for enlightened SNP guests, and vTOM host-visibility management.
- Important symbols/config: `union hv_ghcb`, `hv_ghcb_hypercall()`, `hv_ghcb_negotiate_protocol()`, `hv_snp_boot_ap()`, `hv_snp_hypercall()`, `hv_tdx_hypercall()`, `hv_ivm_msr_{read,write}()`, PFN region accounting (`hv_list_enc_*`), `hv_mark_gpa_visibility()`, `hv_vtom_init()`, and static keys `isolation_type_snp` / `isolation_type_tdx`.
- Dependencies/integration: ties together Hyper-V hypercalls, AMD GHCB/VMGEXIT, Intel TDX hypercalls, memory encryption APIs, x86 platform encryption hooks, IOAPIC/vTPM private MMIO handling, and kexec cleanup.
- Risks/study notes: the memory-sharing path is delicate: pages are made non-present during private/shared conversion to avoid paravisor-routed exception issues. PFN-region accounting is best-effort and warns if rollback fails. Isolation type materially changes both hypercall and MSR access paths.
