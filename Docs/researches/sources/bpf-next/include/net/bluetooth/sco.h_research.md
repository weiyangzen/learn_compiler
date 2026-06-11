# Research: sources/bpf-next/include/net/bluetooth/sco.h

Source group: `group-003831-9555e3c924de`
Grouped report: `Docs/researches/groups/group-003831-9555e3c924de_research.md`

## `sources/bpf-next/include/net/bluetooth/sco.h`
Purpose: minimal socket ABI header for SCO Bluetooth connections.

Important symbols/configuration: `SCO_DEFAULT_MTU`, `struct sockaddr_sco`, socket option `SCO_OPTIONS` with `struct sco_options`, and `SCO_CONNINFO` with `struct sco_conninfo`.

Dependencies: standard socket-family and Bluetooth address types (`sa_family_t`, `bdaddr_t`), plus fixed-width userspace-visible integer types.

Integration role: defines the userspace/kernel interface for SCO socket addressing and querying MTU / connection metadata.

Risks: this is small but ABI-visible; field layout must remain stable. No internal validation logic appears here, so callers must interpret `mtu`/`hci_handle` consistently with implementation elsewhere.

Study notes: mostly a syscall/ioctl-facing contract. Compared with RFCOMM, SCO here exposes very little policy or runtime state.
