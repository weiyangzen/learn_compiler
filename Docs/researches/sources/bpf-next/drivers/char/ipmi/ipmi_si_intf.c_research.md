# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_intf.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_intf.c`
- **Purpose:** Main “system interface” policy engine for KCS/SMIC/BT transports. It drives the low-level state machines, timers, IRQs, kipmid thread, event/message polling, OEM quirks, and SMI registration.
- **Important symbols/config:** `struct smi_info` is the core runtime object. State machine states are `SI_NORMAL` through `SI_HOSED`. Module params `force_kipmid`, `kipmid_max_busy_us`, and `unload_when_empty` affect scheduling and module lifetime. Sysfs attributes expose transport type, params, timeout/interrupt/event stats, and interrupt-enabled state.
- **Dependencies:** Consumes `ipmi_si_sm` handlers (`kcs_smi_handlers`, `smic_smi_handlers`, `bt_smi_handlers`), the generic message layer via `ipmi_register_smi()`, and discovery helpers from `ipmi_si.h` plus platform/PCI/LS2K/parisc enumerators.
- **Integration role:** Sits between concrete register I/O backends and the generic message handler. `sender()` queues one message, `smi_event_handler()` advances the hardware state machine, and completed messages are reinjected via `ipmi_smi_msg_received()`.
- **Risks:** Complex interaction between timer, IRQ, kipmid thread, and upper-layer watch requests. The code explicitly compensates for broken BMC interrupt/global-enable behavior and several Dell OEM quirks; these branches are fragile but clearly intentional. Duplicate-detection/removal logic also mutates the discovered-interface list under a shared mutex.
- **Study notes:** Read in layers: initialization/probing (`ipmi_si_add_smi()`/`try_smi_init()`), runtime engine (`smi_event_handler()` and `handle_transaction_done()`), then shutdown. The code distinguishes “transport transaction complete” from “upper-layer IPMI response handling”; the latter happens after reinjection into `ipmi_msghandler.c`.
