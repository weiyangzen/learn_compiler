# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/amd.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/amd.c`
AMD vendor backend for x86 microcode loading, covering early BSP/AP application, initrd/builtin container parsing, late firmware loading, and per-CPU patch caching. Key symbols are `struct ucode_patch`, AMD container/header structs, `bsp_cpuid_1_eax`, `equiv_table`, and `microcode_amd_ops`; the code splits Zen+ matching (`patch_id` encodes f/m/s) from pre-Zen equivalence-table matching. It depends on firmware/initrd helpers, MSR access, SHA-256 (`verify_sha256_digest()` plus `amd_shas.c`), and the generic `microcode_ops` lifecycle in `core.c`. Main risks are brittle binary parsing, hardcoded cutoff/signing policy tables, special-case family limits, and the unsafe-but-allowed `microcode.amd_sha_check=off` path which taints the kernel.
