# Research: sources/bpf-next/drivers/macintosh/macio-adb.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/macio-adb.c`
Purpose: unified ADB controller driver for the Mac I/O / Hydra ASIC.

Important symbols/configuration: register layout `struct adb_regs`; bit definitions for `intr`, `dcount`, `error`, `ctrl`, `autopoll`; global request queue `current_req`/`last_req`; exported `struct adb_driver macio_adb_driver`.

Dependencies: OF node/resource/IRQ lookup, MMIO, ADB core callback `adb_input()`, IRQ handling, spinlocks.

Integration role: probes compatible node `"chrp,adb0"`, maps registers, enables autopoll and IRQs, then services queued `adb_request`s and unsolicited autopoll data through the unified ADB framework.

Risks: sync requests busy-poll with `while (!req->complete) macio_adb_poll()`; no explicit teardown path shown for IRQ or mapping; reply/autopoll buffers are stack-local and size-limited; no validation that `req->nbytes` fits hardware data registers.

Study notes: requests must start with `ADB_PACKET`; the driver strips that byte before sending; TAG interrupt drives transmit, DFB handles command replies or autopoll packets depending on `current_req->sent`.
