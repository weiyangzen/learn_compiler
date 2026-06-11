# Research: sources/bpf-next/arch/powerpc/platforms/book3s/vas-api.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/book3s/vas-api.c`
- Purpose: character-device userspace API for VAS coprocessor windows, currently aimed at NX-GZIP. It exposes `open`/`ioctl(VAS_TX_WIN_OPEN)`/`mmap`/`close` flow and mediates paste-address mapping plus fault recovery.
- Important symbols: global singleton `coproc_device`; per-fd `struct coproc_instance`; `get_vas_user_win_ref()` for pinning `pid`/`tgid`/`mm`; `vas_update_csb()` for userspace CSB fault reporting; `coproc_mmap()` and `vas_mmap_fault()` for paste-page mapping/rebinding; `vas_register_coproc_api()` / `vas_unregister_coproc_api()` for platform registration.
- Dependencies/config: relies on `struct vas_user_win_ops` callbacks (`open_win`, `close_win`, `paste_addr`) and PowerPC/VAS ABI types from `<asm/vas.h>` and `<uapi/asm/vas-api.h>`. Uses MM helpers (`kthread_use_mm`, `vmf_insert_pfn`, `remap_pfn_range`) and signal delivery on CSB write failure.
- Integration role: thin arch driver layer between generic file operations and lower-level VAS window management owned by another platform component. It also preserves process/thread identity so asynchronous NX page-fault completion can still target the right task.
- Risks: heavy lifetime coupling between `txwin->task_ref`, `mm`, `pid`, and VMA; fault paths intentionally emulate failed paste by editing pt_regs and only work when the faulting instruction matches `PPC_INST_PASTE`; singleton device design means only one registered coprocessor node instance here.
- Study notes: focus on the two fault channels separately: paste-page VMA faults (`vas_mmap_fault`) versus NX request CSB update failures (`vas_update_csb`). The comments are unusually explicit about migration/lost-credit behavior.
