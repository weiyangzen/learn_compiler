# Research: sources/bpf-next/drivers/platform/x86/intel/pmc/cnp.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmc/cnp.c`
Purpose: Cannon Lake PCH platform support and shared suspend/resume policy used by several later Intel client PMC variants.

Important symbols/configuration:
- `cnp_pfear_map`, `cnp_slps0_dbg_maps`, `cnp_ltr_show_map`, `cnp_reg_map`: baseline Cannon Lake register descriptions used directly and inherited by later platforms.
- `disable_c1_auto_demote()` / `restore_c1_auto_demote()`: per-CPU MSR save/restore around suspend.
- `cnl_suspend()` / `cnl_resume()`: shared low-power quirk handlers; suspend forces GBE LTR ignore at index `3`, resume restores it.

Dependencies:
- Uses `on_each_cpu()`, `pm_suspend_via_firmware()`, and MSR accessors from Linux core headers.
- Calls shared helpers `pmc_core_send_ltr_ignore()` and `pmc_core_resume_common()`.

Integration role:
- `cnp_pmc_dev` is a simple `pmc_dev_info` used directly for Cannon Lake and by CPU-ID aliases in `core.c`.
- `cnl_suspend`/`cnl_resume` are reused by Tiger Lake, Meteor Lake, Arrow Lake, Lunar Lake, Panther Lake, and Wildcat Lake descriptors.

Risks:
- C1 auto-demotion handling assumes online CPU mask remains stable during suspend/resume; the comment explains that user space freeze makes this safe, but the assumption is central.
- Hard-coded LTR index `3` encodes platform knowledge that GBE blocks PC10.

Study notes:
- This file is both a platform map and a policy library for later platforms.
- The suspend logic is less about PMC register decoding and more about coordinating CPU MSRs plus PMC LTR-ignore state.
