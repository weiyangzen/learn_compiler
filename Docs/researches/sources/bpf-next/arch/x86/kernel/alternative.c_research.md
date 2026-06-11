# Research: sources/bpf-next/arch/x86/kernel/alternative.c

Source group: `group-000921-b97e6d183cc2`
Grouped report: `Docs/researches/groups/group-000921-b97e6d183cc2_research.md`

## `sources/bpf-next/arch/x86/kernel/alternative.c`
- Purpose: central x86 text-patching engine for alternatives, retpolines, return-thunk rewriting, IBT/CFI/FineIBT transformations, SMP lock-prefix patching, and generic runtime text poking.
- Important symbols/config: `apply_alternatives()`, `apply_retpolines()`, `apply_returns()`, `apply_seal_endbr()`, `alternative_instructions()`, `text_poke*()`, `smp_text_poke_*()`; debug knobs `debug-alternative`, `noreplace-smp`, `cfi=...`; global `alternatives_patched`, `cfi_mode`.
- Dependencies: instruction decoder (`insn_decode_kernel`), text patching/TLB sync helpers, CET IBT, objtool-generated site tables (`__alt_instructions`, `__retpoline_sites`, `__cfi_sites`, etc.), module execmem, perf text-poke events, temporary MM mappings.
- Integration role: this file is the post-boot code-rewriting hub that specializes generic kernel text to the actual CPU and enabled mitigations, and it exposes the reusable runtime text patching primitives used by other subsystems.
- Risks: extremely high coupling to exact instruction encodings and linker-generated metadata; many paths are config-sensitive (`CONFIG_FINEIBT`, `CONFIG_MITIGATION_ITS`, `CONFIG_SMP`, `CONFIG_X86_KERNEL_IBT`); mistakes can silently corrupt executable text or control-flow integrity.
- Study notes: read in layers: basic alternative patching, retpoline/return thunk rewrites, FineIBT/CFI rewriting, then generic text poke infrastructure. `smp_text_poke_batch_finish()` is the core SMP-safe multi-byte patch algorithm using INT3 emulation.
