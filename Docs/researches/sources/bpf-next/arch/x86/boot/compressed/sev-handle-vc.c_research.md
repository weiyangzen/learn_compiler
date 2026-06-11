# Research: sources/bpf-next/arch/x86/boot/compressed/sev-handle-vc.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/sev-handle-vc.c`
Provides the stage-2 SEV-ES/SNP `#VC` handler used before full kernel facilities exist, embedding minimal instruction-decoder support by directly including `inat.c`, `insn.c`, and shared SEV VC emulation code. Key symbols are `vc_decode_insn()`, `insn_has_rep_prefix()`, and `do_boot_stage2_vc()`, which only handles `RDTSC/RDTSCP`, `IOIO`, and `CPUID`; the risk is intentionally narrow coverage, where unsupported exits or setup failures terminate the guest immediately.
