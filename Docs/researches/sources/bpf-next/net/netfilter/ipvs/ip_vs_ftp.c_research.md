# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_ftp.c

Source group: `group-004105-ee92248d646c`
Grouped report: `Docs/researches/groups/group-004105-ee92248d646c_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_ftp.c`
Purpose: IPVS application helper for FTP control/data coordination. It parses FTP control commands/responses, creates related IPVS connection entries for data channels, and uses conntrack/NAT helpers to rewrite passive-mode responses.

Important symbols/configuration:
- Module parameter `ports[]` controls which FTP control ports are monitored; default includes 21.
- `ip_vs_ftp_in()` parses client-side `PORT`, `EPRT`, `PASV`, and `EPSV` commands.
- `ip_vs_ftp_out()` parses server passive-mode replies (`227`, `229`), creates/updates related data-channel connections, and rewrites payload via `nf_nat_mangle_tcp_packet()`.
- `ip_vs_ftp_get_addrport()` is the key parser for both classic and extended FTP address/port syntax.
- `ip_vs_ftp_init_conn()` marks control connections with `IP_VS_CONN_F_NFCT`, requiring conntrack/NAT integration.

Dependencies and integration:
- Depends on TCP/IP header parsing from IPVS core, conntrack/NAT expectation helpers, and IPVS app registration APIs.
- Creates secondary `ip_vs_conn` entries and attaches them to the control connection with `ip_vs_control_add()`.
- Registered per-netns via `ip_vs_ftp_ops`; actual helper instance is registered through `register_ip_vs_app()` plus per-port inclusions.

Risks:
- FTP parsing is payload-sensitive and assumes writable linear skb data after `skb_ensure_writable()`.
- Mangling failure under memory pressure drops the packet path that needed rewriting.
- The helper is stateful through `cp->app_data`; incorrect command/response sequencing could desynchronize passive-vs-active mode handling.
- It only unregisters the app on netns exit when `exiting_module` is set, so runtime module/netns teardown ordering matters.

Study notes:
- Focus on how control-plane text commands are converted into IPVS connection templates for future data channels.
- `ip_vs_ftp_out()` is the most integration-heavy path because it combines parsing, connection creation, NAT payload rewrite, and conntrack expectation setup.
- Extended FTP support (`EPRT`/`EPSV`) is present and AF-aware; classic `PORT`/`PASV` handling is IPv4-specific.
