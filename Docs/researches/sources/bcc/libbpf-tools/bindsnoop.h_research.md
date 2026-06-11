# Research: sources/bcc/libbpf-tools/bindsnoop.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/bindsnoop.h`
- Purpose/role: defines the bind event ABI and compact socket-option bit packing.
- Key points: `struct bind_event` carries address bytes, timestamps, PID, interface, port, proto, opts bitmask, version, and comm; `union bind_options` defines the `freebind/transparent/bind_address_no_port/reuseaddress/reuseport` layout. Study note: userspace assumes the exact `opts` bit ordering when rendering `F/T/N/R/r`.
