# Research: sources/bpf-next/fs/afs/fs_probe.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/fs_probe.c`
- **Purpose:** Probes fileserver endpoints, records responsiveness/capabilities, and schedules periodic reprobes for reachability and route preference.
- **Key symbols:** `afs_endpoint_state`, `afs_fs_probe_fileserver()`, `afs_fileserver_probe_result()`, `afs_wait_for_fs_probes()`, `afs_fs_probe_timer()`, `afs_fs_probe_dispatcher()`.
- **Dependencies/integration:** Works with async `FS.GetCapabilities` calls from `fsclient.c`, server/address lists, and operation-time server selection logic. Probe completion updates per-server flags like `AFS_SERVER_FL_RESPONDING`, `AFS_SERVER_FL_IS_YFS`, and preferred address indices.
- **Risks/study notes:** The probe state is RCU-replaced while callers may still wait on or inspect older versions, so refcount/RCU discipline is central. Fast vs slow polling queues are driven by last response quality; incorrect outstanding-server accounting would break cleanup or timer/work scheduling.
