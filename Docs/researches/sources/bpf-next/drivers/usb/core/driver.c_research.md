# Research: sources/bpf-next/drivers/usb/core/driver.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

## `sources/bpf-next/drivers/usb/core/driver.c`
Purpose: usbcore’s driver-model glue for USB device drivers and interface drivers. It is not a hardware driver; it handles driver registration, matching, probing/unbinding, dynamic IDs, PM/autosuspend entry points, and bus-level callbacks via `usb_bus_type`.

Important symbols/configuration:
- Dynamic ID support: `usb_store_new_id()`, `usb_show_dynids()`, `remove_id_store()`, `usb_create_newid_files()`, `usb_free_dynids()`. Uses global `usb_dynids_lock` and per-driver `dynids.list`.
- Matching path: `usb_match_device()`, `usb_match_one_id_intf()`, `usb_match_one_id()`, `usb_match_id()`, `usb_device_match_id()`, `usb_driver_applicable()`, `usb_device_match()`.
- Probe/unbind path:
  - Device drivers: `usb_probe_device()`, `usb_unbind_device()`, `usb_register_device_driver()`, `usb_deregister_device_driver()`.
  - Interface drivers: `usb_probe_interface()`, `usb_unbind_interface()`, `usb_register_driver()`, `usb_deregister()`.
- Interface claiming helpers for multi-interface drivers: `usb_driver_claim_interface()`, `usb_driver_release_interface()`.
- PM/autosuspend under `#ifdef CONFIG_PM`: `usb_suspend*`, `usb_resume*`, `usb_runtime_*`, `usb_autosuspend_device()`, `usb_autoresume_device()`, `usb_autopm_*()`, USB2 hardware LPM helpers.
- Bus definition: `const struct bus_type usb_bus_type`.

Dependencies:
- Linux driver core: `driver_register()`, `device_attach()`, `device_release_driver()`, `driver_create_file()`, runtime PM APIs.
- USB core helpers from other files: `usb_generic_driver_*`, `usb_set_interface()`, `usb_disable_interface()`, `usb_enable_interface()`, LPM helpers, stream helpers, HCD endpoint flushing.
- Exports many symbols used by client USB drivers and layered frameworks.

Integration role:
- Central bridge between generic Linux device-driver binding and USB-specific semantics.
- Ensures interface/device authorization checks, autosuspend bookkeeping, LPM policy handling, and rebinding logic for reset/resume paths.
- `usb_bus_type.match` delegates interface-vs-device matching here; registration wires driver callbacks into the generic bus.

Risks:
- Probe/unbind paths are stateful and PM-sensitive; failures must restore runtime PM/LPM state correctly.
- Dynamic ID reprobe (`driver_attach()`) can trigger wide rebinding effects.
- `needs_binding`, `needs_altsetting0`, `condition`, and `reset_resume` flags create subtle lifecycle coupling across suspend/resume/reset.
- Autosuspend gating depends on correct per-interface usage counts and remote wakeup requirements.

Study notes:
- Read this as the top-level USB binding state machine.
- Separate device-driver handling from interface-driver handling; they share the same bus but have different match/probe rules.
- The PM section is effectively the contract usbcore enforces around driver `suspend/resume/reset_resume` support.
