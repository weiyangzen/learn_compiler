# Research: sources/bpf-next/arch/arc/include/uapi/asm/page.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/page.h`
Userspace page constants. Kernel builds include `vdso/page.h`; userspace gets default `PAGE_SHIFT=13` / 8K page size unless other headers override it, plus `PAGE_OFFSET=0x80000000`. Integration role is ABI-visible memory layout. Risk: comments admit this default exists partly for noncompliant userspace code.
