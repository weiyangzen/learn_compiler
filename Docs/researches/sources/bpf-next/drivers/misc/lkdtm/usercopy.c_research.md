# Research: sources/bpf-next/drivers/misc/lkdtm/usercopy.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/lkdtm/usercopy.c`
- Purpose: hardened usercopy test suite covering slab object bounds, cache whitelist windows, stack-frame/beyond-stack detection, kernel text copying, vmalloc and folio page-span checks.
- Important symbols/config: volatile `unconst` and `cache_size` force runtime usercopy paths; `whitelist_cache` is built with `kmem_cache_create_usercopy`; helper families `do_usercopy_stack`, `do_usercopy_slab_size`, `do_usercopy_slab_whitelist`, `do_usercopy_page_span`; category `usercopy_crashtypes`.
- Dependencies: `copy_to_user/copy_from_user`, `vm_mmap`, task stack helpers, slab/vmalloc/folio APIs, and `CONFIG_HARDENED_USERCOPY` expectation macros.
- Integration role: adds the usercopy category and owns init/exit for its special cache, called from `core.c`.
- Risks: several tests intentionally copy to pointers outside the current frame or spanning page boundaries; behavior is expected to be fatal when hardening works, and memory corruption is possible if it does not.
- Study notes: `USERCOPY_STACK_BEYOND` only tests `copy_to_user`; `copy_from_user` against another thread’s stack is explicitly skipped because there is no safe non-corrupting variant.
