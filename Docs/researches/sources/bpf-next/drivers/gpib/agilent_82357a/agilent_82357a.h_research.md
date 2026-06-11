# Research: sources/bpf-next/drivers/gpib/agilent_82357a/agilent_82357a.h

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gpib/agilent_82357a/agilent_82357a.h`
Purpose: private protocol/header definitions for the Agilent 82357A/B USB GPIB driver.

Important symbols: USB vendor/device IDs, endpoint numbers, bulk command opcodes, read/write flag bitfields, interrupt flag indices, error/status codes, and control request values. `struct agilent_82357a_priv` stores USB interface pointers, EOS settings, control bits, URBs, locks, timer, and adapter state flags; `struct agilent_82357a_register_pairlet` models register transactions.

Dependencies/integration: used exclusively by `agilent_82357a.c`, alongside `gpibP.h` and `tms9914.h`.

Risks/study notes: comments note “preinit” product IDs for firmware-loading states, but this file alone does not implement firmware upload. Endpoint assignments differ between A and B hardware, which is why attach-time product detection matters.
