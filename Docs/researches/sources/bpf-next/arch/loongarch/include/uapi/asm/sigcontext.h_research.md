# Research: sources/bpf-next/arch/loongarch/include/uapi/asm/sigcontext.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/uapi/asm/sigcontext.h`
- Purpose/keys: signal context ABI, extension record header `sctx_info`, flags, and extension payloads for FPU/LSX/LASX/LBT with alignment/magic constants.
- Deps/role: kernel signal delivery/restoration and libc/userspace signal trampolines.
- Risks/notes: extensible tail design is deliberate; magic/alignment values are ABI-defining.
