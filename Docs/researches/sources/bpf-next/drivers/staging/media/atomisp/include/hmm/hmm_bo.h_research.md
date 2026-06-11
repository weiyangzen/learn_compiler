# Research: sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_bo.h

Source group: `group-003319-cffd7cfeda81`
Grouped report: `Docs/researches/groups/group-003319-cffd7cfeda81_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/include/hmm/hmm_bo.h`
- Purpose: internal buffer-object layer backing HMM, including device-wide virtual address management, page ownership, MMU binding, refcounting, and kernel/user mappings.
- Important symbols/configuration: `struct hmm_bo_device` tracks MMU instance, VM range, global lists, and RB trees for allocated/free ranges; `struct hmm_buffer_object` tracks pages, vmap state, start/end range, refcount, and status flags; lifecycle/status bits include `HMM_BO_ALLOCED`, `HMM_BO_PAGE_ALLOCED`, `HMM_BO_BINDED`, `HMM_BO_MMAPED`, `HMM_BO_VMAPED`, `HMM_BO_ACTIVE`.
- Dependencies: depends on Linux list/RB tree/kref/mutex primitives, `isp_mmu.h`, `hmm_common.h`, and `ia_css_types.h`.
- Integration role: this is the implementation substrate beneath `hmm.h`; it translates abstract ISP pointers into page-backed objects, manages the MMU mappings, and supports searches by ISP virtual address or vmapped kernel address.
- Risks and study notes: BO state is tracked manually with bitmasks, so transition ordering matters; free-space management is nontrivial because equal-sized free nodes are chained with `prev`/`next` instead of inserted directly into the RB tree; `hmm_bo_unref()` only releases internal resources and does not necessarily free the containing object, which is easy to misuse.
