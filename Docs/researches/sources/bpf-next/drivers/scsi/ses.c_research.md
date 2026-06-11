# Research: sources/bpf-next/drivers/scsi/ses.c

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/ses.c`
Purpose: SCSI Enclosure Services driver. It binds enclosure-class devices, reads SES diagnostic pages, registers Linux enclosure devices/components, exposes slot controls/status, and associates end devices with enclosure slots via additional descriptors.

Important symbols/configuration:
- `struct ses_device` caches SES diagnostic pages 1, 2, and 10 plus parsed lengths/type counts.
- `ses_recv_diag()` / `ses_send_diag()` wrap RECEIVE/SEND DIAGNOSTIC with retry policy for unit attention / not ready.
- Page 2 helpers implement enclosure control/status operations:
  - `ses_get_fault()` / `ses_set_fault()`
  - `ses_get_locate()` / `ses_set_locate()`
  - `ses_get_status()`
  - `ses_get_power_status()` / `ses_set_power_status()`
  - `ses_set_active()`
- `ses_enclosure_callbacks` wires these into the generic enclosure subsystem.
- `ses_process_descriptor()` parses additional element descriptors, currently mainly SAS/FCP addressing and slot extraction.
- `ses_enclosure_data_process()` reads descriptive text (page 7) and additional descriptors (page 10) to create/register enclosure components and populate per-component scratch metadata.

Dependencies:
- Generic enclosure subsystem (`enclosure_register`, `enclosure_component_alloc/register`, `enclosure_add_device`, etc.).
- SCSI device/driver core and SAS transport helpers (`sas_get_address`).
- SES diagnostic page formats are parsed manually from byte buffers.

Integration role:
- `ses_probe()` only accepts `TYPE_ENCLOSURE`.
- `ses_interface` is a class interface that reacts to SCSI device add/remove events:
  - enclosure devices cause full SES registration (`ses_intf_add`).
  - ordinary devices may be matched into an existing enclosure by SAS address.
- `ses_intf_remove_enclosure()` / `ses_intf_remove_component()` undo enclosure associations and free cached page data.

Risks:
- Parsing is pointer-arithmetic heavy across variable-length SES pages (`page1`, `page2`, `page7`, `page10`); malformed firmware responses can truncate parsing and drop functionality.
- Page 2 is optional; many control/status accessors silently degrade when unsupported.
- `ses_set_page2_descriptor()` zeroes all page-2 descriptors except the selected one before sending; correctness relies on SES semantics and the cached page layout.
- Matching currently only meaningfully handles SAS/FCP-style descriptor content visible here; unsupported protocols are ignored.

Study notes:
- The driver has two layers: SCSI driver binding (`ses_template`) and a class interface that performs enclosure topology bookkeeping for both enclosure and member devices.
- Component numbering is only assigned for `ENCLOSURE_COMPONENT_DEVICE` and `ENCLOSURE_COMPONENT_ARRAY_DEVICE`; these are the actionable slots for most sysfs controls.
