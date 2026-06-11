# Research: sources/bpf-next/arch/powerpc/kvm/book3s_64_slb.S

Source group: `group-000828-86613d0591ab`
Grouped report: `Docs/researches/groups/group-000828-86613d0591ab_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_64_slb.S`
Defines the low-level SLB load/restore macros used on guest entry and exit for 64-bit Book3S segment-based MMU guests.

- Important symbols/configuration:
  - `LOAD_GUEST_SEGMENTS` flushes host SLB state and rebuilds guest SLB entries from the shadow vCPU save area.
  - `LOAD_HOST_SEGMENTS` clears guest SLB state and restores bolted host entries from the PACA SLB shadow.
  - `SHADOW_SLB_ENTRY_LEN`, `OFFSET_ESID()`, `OFFSET_VSID()` encode shadow layout.
  - `BEGIN_FW_FTR_SECTION ... FW_FEATURE_LPAR` updates the firmware-visible SLB shadow size when running under pseries firmware conventions.
- Dependencies:
  - PACA layout (`PACA_SLBSHADOWPTR`), shadow-vCPU layout (`SVCPU_*`), SLB instructions (`slbmte`, `slbia`), and firmware feature patching.
- Integration role:
  - These are assembly building blocks for Book3S guest/host transitions; they are not standalone control flow.
- Risks:
  - Correctness depends on strict calling conventions documented in the macro comments.
  - A bad shadow SLB entry is only filtered by `SLB_ESID_V`; otherwise the code blindly installs it.
- Study notes:
  - Read this as entry/exit symmetry: guest load path rebuilds the entire guest SLB; host load path restores only bolted entries.
