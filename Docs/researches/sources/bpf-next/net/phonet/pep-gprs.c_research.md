# Research: sources/bpf-next/net/phonet/pep-gprs.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/phonet/pep-gprs.c`
Purpose: bridges a Phonet pipe endpoint socket to a synthetic network device for GPRS/IP carriage.

Important symbols/configuration:
- `struct gprs_dev` stores the attached socket, old callbacks, and created `net_device`.
- `gprs_recv()` turns incoming pipe payloads into `ETH_P_IP`/`ETH_P_IPV6` traffic, with a frag-list workaround for misaligned payloads.
- `gprs_xmit()` sends IP packets out through `pep_write()`.
- `gprs_setup()` configures the netdevice as `ARPHRD_PHONET_PIPE`, point-to-point, no L2 header, MTU-limited.
- `gprs_attach()` allocates/registers the netdevice and hijacks socket callbacks.
- `gprs_detach()` restores socket callbacks and unregisters the device.

Dependencies:
- Relies on PEP helpers (`pep_read`, `pep_write`, `pep_writeable`) from `pep.c` and standard netdevice APIs.

Integration role:
- Optional encapsulation mode enabled from `pep.c` via `PNPIPE_ENCAP`, effectively exposing a Phonet pipe as an IP-capable link.

Risks:
- Callback replacement on a live socket is invasive; attach/detach state ordering matters.
- RX path rewrites fragment layout to avoid copies; skb accounting and nesting assumptions are delicate.
- TX queue wake/stop behavior is tied directly to PEP flow-control signals.

Study notes:
- Focus on the socket-callback interposition pattern and the zero-copy-ish frag-list handling.
