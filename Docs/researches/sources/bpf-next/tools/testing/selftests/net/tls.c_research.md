# Research: sources/bpf-next/tools/testing/selftests/net/tls.c

Source group: `group-004656-35053edc130c`
Grouped report: `Docs/researches/groups/group-004656-35053edc130c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tls.c`
Purpose: very broad kselftest harness for kernel TLS ULP behavior across setup, data I/O, control records, rekeying, splice/sendfile paths, error handling, and multiple cipher/version combinations.

Important symbols/config:
- `TLS_PAYLOAD_MAX_LEN` is the key record-size constant (`16384`).
- `tls_crypto_info_keys` wraps all supported cipher-specific `tls12/13` crypto info structs; `tls_crypto_info_init()` selects the right struct size and metadata.
- `ulp_sock_pair()` creates a connected TCP pair and installs `TCP_ULP="tls"`; if the kernel lacks TLS ULP it marks `notls` instead of hard-failing.
- Control-record helpers: `tls_send_cmsg()`, `__tls_recv_cmsg()`, `tls_recv_cmsg()`.

Dependencies:
- `linux/tls.h`, `linux/tcp.h`, `kselftest_harness.h`, and extensive socket/file syscalls (`sendfile`, `splice`, `vmsplice`, `poll`, `epoll`, `fork`, etc.).
- `/proc/sys/crypto/fips_enabled` is read in a constructor to skip non-FIPS-compliant variants.

Integration role:
- `tls_basic` covers baseline behavior, bad ciphers, sequence wrap, and simple rekey/disconnect cases.
- `tls` fixture variants cover TLS 1.2/1.3 with AES-GCM, CHACHA20, SM4, AES-CCM, ARIA, plus `TLS_RX_EXPECT_NO_PAD`.
- Tests cover send/recv/sendmsg, `MSG_MORE`/`MSG_EOR`, sendfile/splice, peeking, blocking/nonblocking, multi-process readers/writers, shutdown, getsockopt, TLS 1.3 KeyUpdate/rekey, v6 behavior, prequeue/data-steal corner cases.
- `zero_len` injects raw AES-CCM ciphertext to validate zero-length control/data record handling.
- `tls_err` builds malformed/partial/auth-broken record streams to verify errors like `EMSGSIZE`, `EBADMSG`, readiness behavior, and timeout handling.
- Standalone tests also cover `TLS_TX_MAX_PAYLOAD_LEN`, non-established sockets, and `TLS_RX_EXPECT_NO_PAD`.

Risks:
- Large concurrency/timing surface: many forked tests and readiness assertions can be environment-sensitive.
- Some tests intentionally depend on internal TLS recordization behavior and exact errno values.
- The `notls` path skips many checks, so missing kernel TLS support reduces coverage rather than failing.

Study notes:
- This file is a strong executable specification of kTLS UAPI contracts: control-message record typing, rekey ordering, record-boundary semantics for peek/splice/poll, and error propagation on malformed ciphertext.
