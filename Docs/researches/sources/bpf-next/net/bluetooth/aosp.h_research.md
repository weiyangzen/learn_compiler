# Research: sources/bpf-next/net/bluetooth/aosp.h

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/aosp.h`
- Purpose: Optional public interface for AOSP extension support.
- Important symbols/configuration: Real declarations under `CONFIG_BT_AOSPEXT`; inline no-op/`-EOPNOTSUPP` stubs otherwise.
- Dependencies: `struct hci_dev`, config gating.
- Integration role: Lets the rest of Bluetooth core call AOSP hooks without scattering `#ifdef`s.
- Risks: Callers must tolerate stubs returning unsupported when feature is disabled.
- Study notes: This is a standard kernel optional-feature header pattern.
