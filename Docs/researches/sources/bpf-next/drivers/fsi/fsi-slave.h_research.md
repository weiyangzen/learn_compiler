# Research: sources/bpf-next/drivers/fsi/fsi-slave.h

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fsi/fsi-slave.h`
Purpose: private FSI slave descriptor used by drivers under `drivers/fsi/`.

Important symbols: `struct fsi_slave` embeds `struct device` and `struct cdev`, tracks topology (`master`, `id`, `link`), identification (`cfam_id`, `chip_id`), address-space `size`, and timing parameters `t_send_delay` / `t_echo_delay`. `to_fsi_slave()` is the standard container helper.

Dependencies/integration: depends on generic Linux device and cdev infrastructure plus a forward declaration of `struct fsi_master`. It is a common internal bridge between bus-level FSI objects and per-driver logic such as `i2cr-scom.c`.

Risks/study notes: header is data-only; lifetime, locking, and char-device semantics are defined elsewhere. The timing fields and `size` are ABI-relevant for lower-level bus access but their constraints are not visible here.
