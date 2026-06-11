# Research: sources/bpf-next/include/linux/habanalabs/cpucp_if.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/habanalabs/cpucp_if.h`
- Purpose: large host<->CpuCP firmware ABI for HabanaLabs devices, covering event-queue payloads, synchronous control packets, device info, NIC status, HBM repair/security attest data, and related enums/bitfields.
- Important symbols/config: numerous event IDs and packed event payload structs (`hl_eq_*`), `enum cpucp_packet_id`, packet control/result bitfields, core `struct cpucp_packet`, sensor/PLL/MSI enums, device info structs (`cpucp_info`, `cpucp_nic_info`, `cpucp_nic_status`), HBM replacement structs, attestation/signed-info payloads, passthrough type enum.
- Dependencies/integration: includes Ethernet types and `hl_boot_if.h`; this is firmware-facing binary layout used by driver/firmware shared memory and queues.
- Risks: this is strict ABI territory: packed little-endian fields, enum ordering constraints, reserved slots, fixed buffer lengths, and comments warning that entries may only be appended. Many fields are multiplexed unions/bitmasks and easy to decode incorrectly.
- Study notes: comments are unusually rich and describe semantics of most packet IDs; the header doubles as protocol documentation for control-plane messaging.
