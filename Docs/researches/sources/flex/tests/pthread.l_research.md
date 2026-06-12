# Research: sources/flex/tests/pthread.l

## Purpose
This scanner stress-tests reentrant flex scanners under multithreaded use. It creates several threads, gives each thread its own scanner instance, and repeatedly scans input files to flush out thread-safety, scanner-jam, or state-corruption bugs.

## Important APIs / Data Structures
Key scanner-side elements are `%option reentrant`, start conditions `STATE_1` and `STATE_2`, `testwrap`, `process_text`, and generated APIs `testlex_init`, `testset_in`, `testlex`, and `testlex_destroy`. Thread-side data structures include mutexes `next_lock`, `go_ahead`, `file_locks`, the shared filename list, and the `pthread_t threads[N_THREADS]` array.

## Control Flow
The scanner alternates among `INITIAL`, `STATE_1`, and `STATE_2` based on digit and alphabetic tokens, touching `yytext` and `testget_leng(scanner)` in `process_text` to cheaply verify token-buffer validity. If `HAVE_PTHREAD_H` is absent, `main` prints a skip message and returns `77`. Otherwise it initializes one mutex per input file, blocks worker start on `go_ahead`, creates `N_THREADS` threads, then releases them. Each thread repeatedly chooses the next file index under `next_lock`, locks that file’s mutex, creates a fresh scanner, opens the file, scans to EOF, destroys the scanner, unlocks the file, and repeats `N_SCANS` times. The main thread joins all workers, destroys mutexes, frees `file_locks`, and prints `TEST RETURNING OK.`.

## Dependencies
It depends on `config.h`, conditional `<pthread.h>`, the reentrant flex runtime, and one or more text fixtures such as `pthread_1.txt`.

## Integration Points
This file integrates scanner lifetime management with host threading primitives. It is a high-value test for reentrant scanners because each thread owns its own `yyscan_t` while still sharing the executable, allocator, and file list.

## Risks
The global `file_locks` prevent multiple threads from scanning the same file simultaneously, so the test stresses scanner-instance concurrency more than shared-file concurrency. `process_text` is only a light-touch validation and may miss deeper race conditions that do not affect `yytext` length or endpoint bytes.

## Test / Build Signals
Success means either a clean skip with exit `77` on systems without pthreads or, when pthreads are available, successful creation/join of all threads, no scanner jams or crashes, and the final `TEST RETURNING OK.` line.
