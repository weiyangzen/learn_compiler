# Research: sources/bpf-next/fs/afs/vl_probe.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/vl_probe.c`
- Purpose: probes VL servers across all known addresses to determine responsiveness, RTT, and YFS capability.
- Important symbols/configuration: `afs_send_vl_probes()`, `afs_wait_for_vl_probes()`, `afs_vlserver_probe_result()`, `afs_do_probe_vlserver()`, probe flags such as `RESPONDED`, `IS_YFS`, `LOCAL_FAILURE`.
- Dependencies: `afs_vl_get_capabilities()` RPC issuer, addr lists with priority ordering, RxRPC SRTT measurement, and per-server wait queues/spinlocks.
- Integration role: warms and refreshes VL server state so later VL cursor iteration can prefer responsive, lower-latency, and possibly YFS-capable endpoints.
- Risks: probe result aggregation mixes transport failures, aborts, and local key/memory problems; preferred address is overwritten by best RTT among responders; concurrency hinges on `AFS_VLSERVER_FL_PROBING` lock bit and `probe_outstanding`.
- Study notes: compare with fileserver probing in other files; the pattern is similar but VL probing also classifies service identity as AFS VL vs YFS VL.
