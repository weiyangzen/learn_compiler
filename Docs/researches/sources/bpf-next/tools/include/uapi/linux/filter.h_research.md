# Research: sources/bpf-next/tools/include/uapi/linux/filter.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/filter.h`
Purpose: classic socket filter UAPI layered on top of `bpf_common.h`. Important symbols are `struct sock_filter`, `struct sock_fprog`, `BPF_RVAL`, `BPF_MISCOP`, the initializer macros `BPF_STMT`/`BPF_JUMP`, scratch-space constant `BPF_MEMWORDS`, and ancillary-data offsets like `SKF_AD_PROTOCOL`; dependencies are `linux/types.h` and `linux/bpf_common.h`. Integration role: this is the userspace-facing representation for `SO_ATTACH_FILTER` and TUN/TAP filter ioctls. Risks/study notes: negative ancillary offsets are an intentional ABI trick, and this header is classic-BPF specific, so it should not be conflated with modern eBPF instruction encoding.
