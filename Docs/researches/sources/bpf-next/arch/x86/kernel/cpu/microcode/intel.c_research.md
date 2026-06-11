# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/intel.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/intel.c`
Intel vendor backend for early and late microcode loading, signature matching, sanity checking, optional staging via a mailbox MMIO interface, and resume reload. Core symbols are Intel header/extended-signature parsing (`intel_microcode_sanity_check()`, `intel_find_matching_signature()`), blob scanning (`scan_microcode()`), late blob parsing (`parse_microcode_blobs()`), staging state/mailer helpers, and `microcode_intel_ops`. It depends on firmware/initrd, MSRs, CPUID/platform ID, optional architectural staging capability bits, and the generic framework in `core.c`. Main risks are binary-format validation correctness, chunked staging protocol robustness, min-revision late-load safety enforcement, and model-specific blacklist logic (`BDX90`) that blocks known-dangerous late updates.
