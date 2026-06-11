# Research: sources/bpf-next/include/linux/thunderbolt.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/thunderbolt.h`
- Purpose: large internal Thunderbolt/USB4 service API covering domains, XDomain properties/services, protocol handlers, NHI rings, and service-driver interfaces.
- Important symbols: config package types, `enum tb_security_level`, core objects `struct tb`, `tb_xdomain`, `tb_service`, `tb_nhi`, `tb_ring`, property tree structs `tb_property_dir`/`tb_property`, service-driver structs, ring/frame APIs, xdomain path/hopid helpers.
- Configuration/dependencies: almost everything is under `IS_REACHABLE(CONFIG_USB4)`; depends on device core, PCI, UUIDs, IDA/IDR, workqueues, DMA, debugfs, protocol property serialization.
- Integration role: provides the object model for a Thunderbolt domain, remote-domain discovery/properties, service enumeration/binding, protocol-handler dispatch, and host-interface DMA ring management.
- Risks/study notes: this header mixes control-plane objects, wire-format/property abstractions, and DMA rings, so lifetime/locking boundaries are critical; many helpers assume locks (`tb->lock`, `xd->lock`, ring locks) or device refcount discipline; ring descriptor flags reuse bit values for TX/RX meanings, so context matters.
