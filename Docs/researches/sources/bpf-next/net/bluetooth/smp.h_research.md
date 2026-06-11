# Research: sources/bpf-next/net/bluetooth/smp.h

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bluetooth/smp.h`
- Purpose: wire-format and public interface header for Bluetooth SMP in this subtree.
- Important symbols: packed PDU structs for every SMP command (`smp_cmd_pairing`, `smp_cmd_public_key`, `smp_cmd_dhkey_check`, etc), command IDs `SMP_CMD_*`, auth/key-distribution bit masks, failure reason codes, and min/max key sizes.
- Internal key model: enum LTK types distinguishes STK, legacy LTK, responder LTK, SC P-256 LTK, and debug SC LTK. Inline helpers `smp_ltk_is_sc()` and `smp_ltk_sec_level()` convert stored key metadata into security level.
- Dependencies: relies on Bluetooth core types such as `bdaddr_t`, `struct hci_dev`, `struct hci_conn`, and `struct smp_ltk`.
- Integration role: exports the callable SMP API used by the rest of Bluetooth core: security escalation, pairing cancellation, RPA/OOB generation, BR/EDR forcing, and register/unregister hooks.
- Risks/study notes: all PDU structs are `__packed`, so field layout is ABI-relevant. The header mixes protocol constants with internal storage semantics, so separate on-the-wire vs in-kernel meanings when reading.
