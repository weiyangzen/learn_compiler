# Research: sources/bpf-next/tools/include/uapi/linux/memfd.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/memfd.h`
Purpose: UAPI flags for `memfd_create()`, including sealing, executability, and hugetlb size encoding. Important symbols are `MFD_CLOEXEC`, `MFD_ALLOW_SEALING`, `MFD_HUGETLB`, `MFD_NOEXEC_SEAL`, `MFD_EXEC`, and the `MFD_HUGE_*` encodings; dependency is `asm-generic/hugetlb_encode.h`. Integration role: this is a compact flag header reused by userspace when creating anonymous in-memory file descriptors with optional hugepages. Risks/study notes: huge page encodings are availability-dependent on the running system, and `MFD_NOEXEC_SEAL`/`MFD_EXEC` are policy-significant flags that should not be mixed casually.
