# Research: sources/bpf-next/samples/rpmsg/rpmsg_client_sample.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rpmsg/rpmsg_client_sample.c`
- Purpose / key symbols: minimal rpmsg client that matches channel name `"rpmsg-client-sample"`, sends `"hello world!"` on probe, echoes more traffic from the callback until `rx_count` reaches module parameter `count`, then stops.
- Dependencies / integration / risks / study notes: depends on the rpmsg bus and endpoint send path (`rpmsg_send`), with per-device state stored in `instance_data`; integration role is demonstration of `probe`, `callback`, and `remove`; risk is that it intentionally self-drives a ping-pong exchange and has no flow control or payload validation beyond debug hex dumps.
