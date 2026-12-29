# Is VANTHERA's service up?

A timer at GitHub asks our service from outside and writes down whether it answered: every ten minutes, as far as
GitHub's timer keeps its time. `days.csv` holds one line for each day (UTC): how often it was asked, and how often it
answered.

A look counts as answered when the service says that it runs (status 200 and `"ok":true`, within 10 seconds) at one of
at most three tries in about a minute.

Counted since 29 December 2026. Nothing else is in this repository.
