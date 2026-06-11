# Research: sources/bpf-next/drivers/net/ovpn/io.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/ovpn/io.c`
Implements OVPN data-path ingress/egress around encryption, decryption, peer lookup, keepalive detection, and delivery to the tunnel netdevice. Key flows are `ovpn_net_xmit()` for outbound peer selection and GSO handling, `ovpn_recv()` for inbound key-slot lookup, `ovpn_encrypt_post()` / `ovpn_decrypt_post()` as async crypto completions, and `ovpn_netdev_write()` which injects decrypted packets through GRO cells after scrub/reset. Dependencies are peers, sockets, AEAD crypto, packet-ID validation, netlink key-swap notification, UDP/TCP transport send helpers, and skb metadata helpers. Risks/study notes: async completions own peer/key-slot refs, keepalives are magic 16-byte payloads, and decrypt path enforces RPF plus endpoint-update logic only for UDP-backed peers.
