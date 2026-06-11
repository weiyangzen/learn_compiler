# Research: sources/bpf-next/tools/usb/usbip/src/usbipd.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbipd.c`
**Purpose:** usbip daemon serving exportable devices over TCP, with optional device/vUDC mode. **Important symbols:** global `driver`, request handlers `recv_request_devlist()`/`recv_request_import()`, `recv_pdu()`, accept/fork loop `process_request()`, address setup `listen_all_addrinfo()`, `do_standalone_mode()`, CLI parsing including `--device`, `--daemon`, `--pid`, IPv4/IPv6 selection. **Dependencies/integration:** combines network helpers with either `host_driver` or `device_driver`, optional libwrap access control, and syslog/stderr logging. **Risks/study notes:** daemon forks one child per accepted connection and only handles a single request per child; negative `ppoll()` results terminate the main loop broadly, including signal interruptions.
