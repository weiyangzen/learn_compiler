## `sources/bpf-next/drivers/char/ipmi/ipmi_msghandler.c`
- **Purpose:** Core IPMI message router for the stack. It owns interface/user lifetime, request formatting, response matching, event delivery, BMC registration, periodic timeout handling, and panic-path behavior.
- **Important symbols/config:** `struct ipmi_smi`, `struct ipmi_user`, `struct seq_table`, `struct bmc_device`; module params include `panic_op`, `maintenance_mode_timeout_ms`, `default_retry_ms`, `default_maintenance_retry_ms`, `default_max_retries`, `max_users`, and `max_msgs_per_user`. `IPMI_TIMEOUT_TIME`, `IPMI_REQUEST_EV_TIME`, and `IPMI_DYN_DEV_ID_EXPIRY` drive retry/event/BMC refresh timing.
- **Dependencies:** Uses Linux driver core, workqueues, timers, panic notifier, sysfs/platform-device APIs, RCU, and the exported IPMI UAPI/kernel interfaces from `<linux/ipmi*.h>`. It expects lower-layer `ipmi_smi_handlers` implementations to provide send/poll/watch/maintenance hooks.
- **Integration role:** This is the hub every SMI backend plugs into via `ipmi_add_smi()`/`ipmi_unregister_smi()`. Upper modules create `ipmi_user`s, send via `ipmi_request_*()`, register command/event consumers, and receive callbacks through queued `smi_work`.
- **Risks:** Very concurrency-heavy: mixed mutex/spinlock/RCU/refcount usage, panic special-casing, and requeue semantics make lifetime bugs plausible. `null_user_handler` is reused for synchronous internal fetches (device ID/GUID/channel scan), so unexpected inbound traffic during those windows is sensitive. Sequence-slot exhaustion returns `-EAGAIN`; maintenance mode and shutdown state can reject traffic.
- **Study notes:** Follow the flow `ipmi_request_settime()` -> `i_ipmi_request()` -> `i_ipmi_req_*()` -> `smi_send()` for transmit, and `ipmi_smi_msg_received()` -> `handle_one_recv_msg()` for receive. The BMC/sysfs side hangs off `__bmc_get_device_id()` and `__ipmi_bmc_register()`. Panic handling is separate: `panic_event()` flips `run_to_completion` and uses `_ipmi_panic_request_and_wait()`.

## `sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.c`
- **Purpose:** Helper that materializes an IPMI platform device plus software-node properties from `struct ipmi_plat_data`.
- **Important symbols/config:** `ipmi_platform_add()` builds `struct resource r[4]` and `struct property_entry pr[6]`, handling SI vs SSIF, register count/spacing defaults, optional IRQ, and properties like `"ipmi-type"`, `"slave-addr"`, `"addr-source"`, `"reg-shift"`, `"reg-size"`, and `"i2c-addr"`.
- **Dependencies:** Relies on platform device APIs, managed software nodes, and constants/types from `ipmi_plat_data.h` and `ipmi_si.h`.
- **Integration role:** Shared constructor used by hardcoded and hot-add paths to create discoverable devices consumed later by system-interface or SSIF drivers.
- **Risks:** Resource sizing is inferred from SI type (`BT` gets 3 registers, other valid SI types 2); a bad `type`, `regsize`, or `regspacing` silently produces malformed resources. Invalid/SSIF interfaces intentionally skip resources and depend entirely on properties.
- **Study notes:** This file is thin but central to fake/platform-backed enumeration. It is the bridge between parameter parsing and normal driver probe paths.

## `sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.h`
- **Purpose:** Small shared definition header for IPMI platform-device construction.
- **Important symbols/config:** `enum ipmi_plat_interface_type` distinguishes `IPMI_PLAT_IF_SI` vs `IPMI_PLAT_IF_SSIF`; `struct ipmi_plat_data` carries interface type, SI subtype, address space, base address, register layout, IRQ, slave address, and `enum ipmi_addr_src`.
- **Dependencies:** Includes `<linux/ipmi.h>` for address-source enums; declares `ipmi_platform_add()`.
- **Integration role:** Common ABI between discovery/parsing modules and the platform-device helper implementation.
- **Risks:** Semantics of `type` and `space` are overloaded by interface kind (`si_type`/`addr_space` for SI, interface number/I2C-oriented meaning for SSIF), so callers must populate fields consistently.
- **Study notes:** Treat this as construction metadata, not runtime state. It matters mainly because several code paths write into the same structure before calling `ipmi_platform_add()`.

## `sources/bpf-next/drivers/char/ipmi/ipmi_powernv.c`
- **Purpose:** OPAL/PowerNV IPMI SMI backend that adapts the generic IPMI message handler to firmware calls `opal_ipmi_send()` and `opal_ipmi_recv()`.
- **Important symbols/config:** `struct ipmi_smi_powernv` stores OPAL interface ID, one outstanding `cur_msg`, a shared `opal_msg` buffer, IRQ, and `msg_lock`. Handler table `ipmi_powernv_smi_handlers` wires the backend into the generic layer.
- **Dependencies:** Depends on device tree properties (`ibm,ipmi-interface-id`, `interrupts`), OPAL firmware interfaces, Linux IRQ APIs, and exported `ipmi_register_smi()`/`ipmi_unregister_smi()`.
- **Integration role:** Implements a minimal single-request transport. `sender()` refuses concurrency with `IPMI_NODE_BUSY_ERR`; completion comes from IRQ or `poll()`, then gets reinjected upward with `ipmi_smi_msg_received()`.
- **Risks:** Backend assumes exactly one in-flight request; any higher-layer expectation of deeper queueing is pushed back via busy errors. `probe()` mixes `devm_*` allocation with manual frees, and `request_irq(..., IRQ_TYPE_LEVEL_HIGH, ...)` uses a trigger flag in the IRQ flags slot, which is unusual and worth checking against the platform’s expectations.
- **Study notes:** Receive path validation is shallow: it checks size and OPAL message version, then copies directly into the generic response buffer. Event support and run-to-completion hooks are stubs.

## `sources/bpf-next/drivers/char/ipmi/ipmi_poweroff.c`
- **Purpose:** Installs an IPMI-backed `pm_power_off` hook and chooses a platform-specific power-off sequence after discovering an SMI.
- **Important symbols/config:** Module params `ifnum_to_use` and `poweroff_powercycle`; watcher callbacks `ipmi_po_new_smi()`/`ipmi_po_smi_gone()`; preallocated `halt_smi_msg`/`halt_recv_msg` for shutdown/panic-safe messaging; poweroff strategy table `poweroff_functions[]`.
- **Dependencies:** Uses the generic IPMI user API (`ipmi_create_user`, `ipmi_request_supply_msgs`, `ipmi_poll_interface`), SMI watcher registration, `pm_power_off`, and optional proc/sysctl exposure.
- **Integration role:** A consumer of the message-handler API. On first acceptable interface it probes `GET_DEVICE_ID`, detects ATCA/CPI1/chassis behavior, then swaps in `ipmi_poweroff_function()`.
- **Risks:** Global static state means one chosen interface at a time. Detection logic is vendor/platform heuristic and depends on specific payload offsets in `halt_recv_msg`. It reuses one static message pair for all requests, so the implementation assumes serialized execution.
- **Study notes:** There are two request styles: completion-based (`ipmi_request_wait_for_response`) and polling/run-to-completion (`ipmi_request_in_rc_mode`) for late shutdown contexts. The actual powerdown logic is platform-specific command composition, not generic chassis-only behavior.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si.h`
- **Purpose:** Public internal header for system-interface backends/discovery code.
- **Important symbols/config:** `enum si_type`, `enum ipmi_addr_space`, `struct ipmi_match_info`, and especially `struct si_sm_io`, which abstracts register I/O, resource metadata, IRQ setup/cleanup hooks, slave address, and device linkage.
- **Dependencies:** Includes core IPMI, IRQ, and platform-device headers; declares cross-file functions such as `ipmi_si_add_smi()`, `ipmi_si_remove_by_dev()`, `ipmi_std_irq_setup()`, and init/shutdown hooks for platform/PCI/LS2K/parisc paths.
- **Integration role:** Contract between discovery/probe code and the main SI engine in `ipmi_si_intf.c`. Backends fill `si_sm_io`, then hand it to `ipmi_si_add_smi()`.
- **Risks:** `si_sm_io` is mutable during setup; some fields are input-only from probe code while others are backfilled by generic setup. Misunderstanding ownership of `io_setup`, `irq_setup`, or `addr_info` can break cleanup paths.
- **Study notes:** This header defines the layering: discovery code does addressing and low-level access wiring; `ipmi_si_intf.c` owns the state machine policy.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_hardcode.c`
- **Purpose:** Parses module parameters for statically configured SI devices and turns them into platform devices.
- **Important symbols/config:** Arrays `addrs`, `ports`, `irqs`, `regspacings`, `regsizes`, `regshifts`, `slave_addrs`, plus `type` string parsing. `ipmi_hardcode_init_one()` fills `struct ipmi_plat_data` with `SI_HARDCODED`.
- **Dependencies:** Uses `module_param_*`, `match_string()`, `si_to_str[]`, and `ipmi_platform_add()`.
- **Integration role:** Runs during SI initialization to seed `"hardcode-ipmi-si"` platform devices before broader platform/PCI discovery. `ipmi_si_hardcode_match()` is later used to suppress firmware duplicates.
- **Risks:** No strong cross-array validation; each index independently pulls optional spacing/size/irq/shift/slave values. A malformed `type` string silently skips only that interface instance.
- **Study notes:** The string splitting is destructive on `si_type_str` in init memory. Hardcoded ports and MMIO addresses are each emitted separately, so one logical slot can generate two devices if both are set.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_hotmod.c`
- **Purpose:** Supports runtime add/remove of SI platform devices through the writable `hotmod` module parameter.
- **Important symbols/config:** Grammar is `add|remove,kcs|bt|smic,mem|i/o,<address>[,rsp=...][,rsi=...][,rsh=...][,irq=...][,ipmb=...]`, parsed by `parse_hotmod_str()`. Added devices get name `"hotmod-ipmi-si"` and `addr_source = SI_HOTMOD`.
- **Dependencies:** Uses module-param callback infrastructure, string parsing helpers, `ipmi_platform_add()`, and `ipmi_si_remove_by_data()`.
- **Integration role:** Runtime provisioning layer above the normal platform-device path. Removal only unregisters devices that both match the address/type and are platform devices named `"hotmod-ipmi-si"`.
- **Risks:** Parsing is destructive and permissive; malformed segments abort the whole write. `hotmod_nr` only increments for adds, so instance numbering is monotonic and not reused. Removal depends on address/type matching only, so ambiguous duplicates could be awkward.
- **Study notes:** The handler supports multiple operations in one write separated by `:`. Returned value is `strlen(val)` on success, matching sysfs-style “all bytes consumed”.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_intf.c`
- **Purpose:** Main “system interface” policy engine for KCS/SMIC/BT transports. It drives the low-level state machines, timers, IRQs, kipmid thread, event/message polling, OEM quirks, and SMI registration.
- **Important symbols/config:** `struct smi_info` is the core runtime object. State machine states are `SI_NORMAL` through `SI_HOSED`. Module params `force_kipmid`, `kipmid_max_busy_us`, and `unload_when_empty` affect scheduling and module lifetime. Sysfs attributes expose transport type, params, timeout/interrupt/event stats, and interrupt-enabled state.
- **Dependencies:** Consumes `ipmi_si_sm` handlers (`kcs_smi_handlers`, `smic_smi_handlers`, `bt_smi_handlers`), the generic message layer via `ipmi_register_smi()`, and discovery helpers from `ipmi_si.h` plus platform/PCI/LS2K/parisc enumerators.
- **Integration role:** Sits between concrete register I/O backends and the generic message handler. `sender()` queues one message, `smi_event_handler()` advances the hardware state machine, and completed messages are reinjected via `ipmi_smi_msg_received()`.
- **Risks:** Complex interaction between timer, IRQ, kipmid thread, and upper-layer watch requests. The code explicitly compensates for broken BMC interrupt/global-enable behavior and several Dell OEM quirks; these branches are fragile but clearly intentional. Duplicate-detection/removal logic also mutates the discovered-interface list under a shared mutex.
- **Study notes:** Read in layers: initialization/probing (`ipmi_si_add_smi()`/`try_smi_init()`), runtime engine (`smi_event_handler()` and `handle_transaction_done()`), then shutdown. The code distinguishes “transport transaction complete” from “upper-layer IPMI response handling”; the latter happens after reinjection into `ipmi_msghandler.c`.

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_ls2k.c`
- **Purpose:** Loongson-2K-specific KCS register backend for the generic SI engine.
- **Important symbols/config:** Versioned MMIO accessors `ls2k_mem_inb_v0/v1` and `ls2k_mem_outb_v0/v1`; hardware register offsets like `LS2K_KCS_REG_STS`, `LS2K_KCS_REG_DATA_IN/OUT`, FIFO head/tail registers, and status bits `LS2K_KCS_STS_*`.
- **Dependencies:** Uses MMIO helpers, bitfield macros, platform-driver APIs, and `ipmi_si_add_smi()` with `ipmi_kcs_si_info`.
- **Integration role:** Provides `io_setup` and register read/write semantics for a specific hardware block, then delegates everything else to `ipmi_si_intf.c`.
- **Risks:** `ioremap(io->addr_data, io->regspacing)` maps only `regspacing` bytes, and probe sets `regspacing` to full resource size; that overloading works here but is semantically confusing. The v0/v1 accessors encode device-specific FIFO semantics and silently drop writes when IBF/FIFO-full conditions are present.
- **Study notes:** Version probing is hardware-defined via `LS2K_KCS_VERSION`. The backend exposes only KCS/MMIO; no IRQ setup is shown here, so operation appears polled unless another layer populates IRQ handling.
