# Research: sources/bpf-next/fs/smb/smbdirect/socket.c

Source group: `group-003672-8a1a65be5eea`
Grouped report: `Docs/researches/groups/group-003672-8a1a65be5eea_research.md`

## `sources/bpf-next/fs/smb/smbdirect/socket.c`
- Purpose: socket object construction, parameter/logging setup, cleanup scheduling, disconnect/destroy orchestration, bind/shutdown, and reference-counted lifetime management.
- Important symbols/configuration: `smbdirect_socket_init_new()`, `..._create_kern()`, `..._create_accepting()`, `smbdirect_socket_set_initial_parameters()`, `__smbdirect_socket_schedule_cleanup()`, `smbdirect_socket_cleanup_work()`, `smbdirect_socket_destroy_sync()`, `smbdirect_socket_wait_for_credits()`.
- Dependencies: RDMA CM ID creation/bind/disconnect/destruction, workqueue disabling helpers, mempool/QP/MR cleanup helpers, logging hooks from `socket.h`.
- Integration role: owns the top-level socket lifecycle and is the central error-path coordinator used by almost every other file.
- Risks: cleanup is deliberately two-stage and asynchronous; correctness depends on disabling work before requeue, holding the RDMA handler lock around disconnect, and converting intermediate statuses into terminal failed/disconnected states. Listener teardown recursively schedules cleanup for children.
- Study notes: the `disconnect` and `destroy` krefs separate transport shutdown from backing-memory ownership; `smbdirect_socket_release()` triggers both layers.
