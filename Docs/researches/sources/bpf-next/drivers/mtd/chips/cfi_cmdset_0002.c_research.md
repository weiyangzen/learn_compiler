# Research: sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0002.c

Source group: `group-002329-5653e71b596f`
Grouped report: `Docs/researches/groups/group-002329-5653e71b596f_research.md`

## `sources/bpf-next/drivers/mtd/chips/cfi_cmdset_0002.c`
Purpose: AMD/Fujitsu CFI command-set NOR flash driver (`0x0002`), also aliased as `0006` and `0701`. It implements probe/fixup, read/write/erase, OTP/SecSi support, panic-write support, optional PPB locking, XIP, and suspend/resume/reset behavior.

Important symbols/configuration: `cfi_cmdset_0002()` constructs `mtd_info`, installs defaults, reads AMD PRI, validates versions up to `1.5`, applies fixups, and sets unlock addresses. Fixup tables handle broken CFI boot-block reporting, Atmel PRI conversion, SecSi enablement, old SST sector geometry, S29GL/S29NS geometry repair, write-buffer enablement, and device quirks like `CFI_QUIRK_DQ_TRUE_DATA`. `cfi_use_status_reg()` / `cfi_check_err_status()` switch polling mode for devices that require status-register completion instead of DQ toggling. Core arbitration is in `get_chip()` / `put_chip()`, with Micron M29EW-specific erase suspend/resume workarounds. Writes split into word and buffer paths (`do_write_oneword*`, `do_write_buffer*`), plus `cfi_amdstd_panic_write()` for crash logging. OTP handling is built around SecSi-style entry/exit helpers and `cfi_amdstd_otp_walk()`. Advanced sector protection (PPB) support is conditionally enabled from device tree when supported.

Dependencies: MTD/map/CFI/XIP infrastructure, reboot notifier, optional OF/device-tree property `use-advanced-sector-protection`, `fwh_lock.h`, crash-log consumers via `_panic_write`.

Integration role: selected by `CONFIG_MTD_CFI_AMDSTD` as the AMD/Fujitsu NOR backend; it adapts raw flash command protocols to generic MTD operations and supports vendor-specific protection/OTP behaviors.

Risks: heavy reliance on vendor quirks and broken-table repairs; timeout handling mixes CFI-derived values with conservative fallbacks; panic-write path intentionally bypasses normal locking, so it trades safety for survivability; PPB unlock re-locks sectors by scanning the whole chip and assumes locking state can be restored correctly; M29EW suspend/resume bugs require command/delay sequencing that is easy to regress.

Study notes: compare this file against `cfi_cmdset_0001.c` to see the two major NOR command-set state machines. The most distinctive parts here are status-register polling support, SecSi/OTP logic, panic-write support, and PPB locking driven by device-tree opt-in.
