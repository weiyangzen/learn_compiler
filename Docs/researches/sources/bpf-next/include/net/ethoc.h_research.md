# Research: sources/bpf-next/include/net/ethoc.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/ethoc.h`
Purpose: legacy platform-data definition for the OpenCores Ethernet driver. Important symbols: `struct ethoc_platform_data` with MAC address, PHY ID, clock frequency, and endianness flag. Dependencies/integration: board/platform code passes this into the driver at probe time. Risks/study notes: classic platform-data ABI means field meaning must stay stable for older non-DT users.
