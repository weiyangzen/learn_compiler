# Research: sources/bpf-next/arch/s390/include/asm/schid.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/schid.h`
Tiny helper layer over `uapi/asm/schid.h` for `struct subchannel_id`. `init_subchannel_id()` zeroes and forces `one = 1`, while `schid_equal()` does a raw `memcmp`; this is simple and layout-dependent, so packed-field stability in the UAPI struct is essential.
