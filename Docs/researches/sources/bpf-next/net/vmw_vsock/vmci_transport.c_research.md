# Research: sources/bpf-next/net/vmw_vsock/vmci_transport.c

Source group: `group-004153-87cdd7a542dd`
Grouped report: `Docs/researches/groups/group-004153-87cdd7a542dd_research.md`

## `sources/bpf-next/net/vmw_vsock/vmci_transport.c`
- Purpose: VMware VMCI-based vsock transport implementing datagram support and stream control-plane/queue-pair setup over VMCI datagrams/events.
- Important symbols/configuration:
  - `struct vmci_transport` is both the per-socket private state type and the static backend transport object name; per-socket access goes through `vmci_trans(vsk)`.
  - Control-plane packets use `struct vmci_transport_packet` with types like `REQUEST`, `NEGOTIATE`, `OFFER`, `ATTACH`, `RST`, `SHUTDOWN`, `WAITING_*`, and their `*2` protocol-negotiating variants.
  - `PROTOCOL_OVERRIDE` and helpers `vmci_transport_old_proto_override()` / `vmci_transport_new_proto_supported_versions()` influence protocol-version negotiation.
  - Cleanup of detached resources is deferred through `vmci_transport_cleanup_work` and `vmci_transport_cleanup_list`.
- Dependencies:
  - Deeply coupled to VMCI APIs: datagram handles, queue pairs, event subscription, context IDs, privilege checks, and peer ownership queries.
  - Uses notification-ops indirection from `vmci_transport_notify.h` to abstract protocol-version-specific stream flow control.
- Integration role:
  - Provides both DGRAM transport support and stream connect/listen/connected state handling for VMware environments.
  - Registers as DGRAM always, then dynamically registers host-to-guest or guest-to-host stream capability through `vmci_register_vsock_callback()`.
- Risks:
  - The listen/connecting handshake is complex and split across async bottom-half, workqueue, and event callbacks; ordering bugs would surface as stuck connects or leaked pending sockets.
  - Security policy is transport-specific: “trusted” sockets and restricted VM contexts alter whether datagrams/streams are allowed.
  - Resource lifetime is nontrivial: detach subscriptions, queue-pair handles, datagram handles, and callback-visible `sk` pointers all need careful teardown.
  - Old/new protocol negotiation fallback behavior is compatibility-critical and easy to regress.
- Study notes:
  - This is the most protocol-heavy backend in the subset; understanding `REQUEST/NEGOTIATE/OFFER/ATTACH` is key.
  - The file mixes transport registration, control-packet encoding, socket state machine, and resource cleanup; tracing the connect handshake end-to-end is the most effective reading path.
