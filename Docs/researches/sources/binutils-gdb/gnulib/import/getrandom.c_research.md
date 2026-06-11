# Research: sources/binutils-gdb/gnulib/import/getrandom.c

Source group: `group-000420-d774b6ab1845`
Grouped report: `Docs/researches/groups/group-000420-d774b6ab1845_research.md`

## `sources/binutils-gdb/gnulib/import/getrandom.c`
Purpose: portability implementation of `getrandom`. It uses Windows crypto APIs, native `getrandom`, or `/dev/urandom` and `/dev/random`.

Important symbols: `getrandom`, `GRND_RANDOM`, `GRND_NONBLOCK`, Windows `BCryptGenRandomFunc`, `CryptGenRandom`, static `randfd[2]`. On Unix fallback, fd caching separates nonce and blocking-random devices.

Dependencies: `<sys/random.h>`, `fcntl`, `unistd`, Windows crypto headers/APIs, `minmax.h`. Integration role is entropy acquisition for security-sensitive or randomized features.

Risks/study notes: Unix fallback does a single `read`, so short reads are possible and must be handled by callers if they expect full length. Windows path degrades from modern BCrypt to deprecated CryptoAPI, then to `ENOSYS`.
