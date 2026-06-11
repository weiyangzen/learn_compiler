# Research: sources/bcc/tools/sslsniff.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/sslsniff.py`
- Purpose: captures plaintext buffers on SSL/TLS library read/write calls and optionally handshake latency across OpenSSL, GnuTLS, and NSS.
- Important symbols: `probe_SSL_data_t` with timestamp, delta, pid/tid/uid, len, direction (`rw`), comm, and inline buffer; maps `start_ns` and `bufs`; perf outputs `perf_SSL_rw` and `perf_SSL_do_handshake`.
- Dependencies/config: uprobes/uretprobes on library symbols, `--extra-lib` validator, optional hexdump/latency/UID/TID/comm filters; extra DNS-like library discovery is not used here.
- Integration role: library-agnostic TLS plaintext sniffer built by reusing one BPF program and multiple symbol-attachment helpers.
- Risks/study notes: handshake probing inside `attach_openssl()` hardcodes `name="ssl"` instead of the passed `lib`, so extra OpenSSL library paths do not fully participate; `start_ns` is shared between data and handshake timing and keyed only by TID; captured buffers are truncated to `--max-buffer-size`.
