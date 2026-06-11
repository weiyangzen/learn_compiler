# Research: sources/bpf-next/arch/x86/kernel/cpu/amd.c

Source group: `group-000923-a33962e94028`
Grouped report: `Docs/researches/groups/group-000923-a33962e94028_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/amd.c`
- Purpose: main AMD CPU initialization/quirk file spanning legacy K5/K6/K7 through Zen generations, including feature discovery, errata mitigations, NUMA/node fixups, memory-encryption probing, reset-reason reporting, and debug-register helpers.
- Important symbols/configuration: `early_init_amd()`, `bsp_init_amd()`, `init_amd()`, many family-specific helpers (`init_amd_k6`, `init_amd_k8`, `init_amd_zen*`), microcode match tables (`amd_tsa_microcode`, `amd_zenbleed_microcode`, etc.), `early_detect_mem_encrypt()`, `cpu_detect_tlb_amd()`, `amd_cpu_dev`, exported `amd_get_dr_addr_mask()`, `amd_check_microcode()`.
- Dependencies: MSR/CPUID access, DMI, NUMA/APIC mapping, SEV/SNP plumbing, resctrl, PCI config space, cacheinfo, suspend/resume interaction for RDRAND hiding, late initcalls for FCH reset status and AGESA DMI printing.
- Integration role: vendor backend registered via `cpu_dev_register(amd_cpu_dev)`; it stamps CPU caps/bugs, enables/clears mitigations, tunes MSRs, fixes topology/node metadata, and exposes AMD-specific helper APIs used elsewhere.
- Risks: dense accumulation of family/model/stepping-specific behavior; many mitigations rely on microcode revision tables; some feature exposure is rewritten by clearing CPUID-backed bits through MSRs; incorrect virtualization detection could apply host-only quirks in guests.
- Study notes: read in layers: `early_init_amd()` for foundational caps, `bsp_init_amd()` for boot-CPU-wide policy, `init_amd()` for per-CPU/family dispatch. The Zen helper split is the easiest way to organize the later half.
