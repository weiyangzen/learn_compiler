# Research: sources/bpf-next/tools/testing/selftests/kvm/lib/x86/sev.c

Source group: `group-004626-f8a382f24716`
Grouped report: `Docs/researches/groups/group-004626-f8a382f24716_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/lib/x86/sev.c`
- Purpose: SEV/SEV-ES/SNP guest lifecycle helpers for VM initialization, launch/update/finish flows, and encryption of protected guest memory ranges.
- Important symbols/config: `encrypt_region()`, `sev_vm_init()`, `sev_es_vm_init()`, `snp_vm_init()`, `sev_vm_launch*()`, `snp_vm_launch_*()`, `vm_sev_create_with_one_vcpu()`, `vm_sev_launch()`. The code iterates `protected_phy_pages` sparsebit ranges and switches behavior for SNP vs legacy SEV.
- Dependencies/integration/risk/study notes: depends on KVM SEV ioctls, per-region `protected_phy_pages`, `vm_mem_set_private()`, and SNP/SEV launch-update helpers. Risks are subtle memory-state correctness and ordering: encryption only touches pages marked protected, protected page tables become unreadable to host (`is_pt_protected`), and behavior differs significantly between VM types. Study `encrypt_region()` first because it explains how sparsebit-backed page metadata drives launch updates.
