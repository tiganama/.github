<p align="center">
  <a href="https://tiganama.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/hero-dark.png">
      <img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/hero-light.png" alt="This is Tiganama, the comprehension layer for cyber threat data. Raw codes such as AV:N are read out in plain language: reachable from the internet." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://tiganama.com"><b>Website</b></a> ·
  <a href="https://tiganama.com/briefings">Briefings</a> ·
  <a href="https://tiganama.com/learn">Academy</a> ·
  <a href="https://tiganama.com/member-tools">Dashboard</a> ·
  <a href="https://tiganama.com/developers">API and MCP</a> ·
  <a href="#lab">Lab</a>
</p>

The cyber landscape is full of technical signals, but signals alone don't tell the whole story.

We build Tiganama to tell you that story: which security flaws attackers are using, whether they affect the technology you run, and what to fix first. It is written for the people who have to act on the answer, including those who don't work in security.

Our story is based on official data. We collect public threat data four times a day from sources such as CISA, NVD, FIRST and JPCERT/CC, and explain it in **English, Bahasa Indonesia and Japanese**.

| | OUR PLATFORM |
|---|---|
| [**Briefings**](https://tiganama.com/briefings) | New threats explained in a few minutes, with sources. Written by AI, with every CVE ID, number and date checked against the source data. |
| [**Database**](https://tiganama.com/database) | Every published CVE, in plain language |
| [**Academy**](https://tiganama.com/learn) | 33 courses in IT security, risk and audit, built on real-world scenarios |
| [**Dashboard**](https://tiganama.com/member-tools) | The flaws in the products you use, and what to patch first |
| [**API & MCP**](https://tiganama.com/developers) | Build your own tools using our robust datasets |


Briefings, the database and the public tools are free and need no account.

Download our product kits :

| [English](https://tiganama.com/product-kit/Tiganama-EN.pdf) | [Bahasa Indonesia](https://tiganama.com/product-kit/Tiganama-ID.pdf) | [Japanese](https://tiganama.com/product-kit/Tiganama-JP.pdf) |

## See what to fix first

<p><a href="https://tiganama.com/member-tools"><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/vulnerability-explorer.png" alt="The Vulnerability explorer: newly exploited flaws per month, with filters for activity, environment and vendor" width="100%"></a></p>

Click any bar or month in the Vulnerability explorer and the rest of the page follows. Add the products you use to **My stack** and Tiganama checks them for known flaws every day.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/threat-groups.png" alt="Threat groups: a heat map of the attack techniques each group is known to use"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/ransomware-explorer.png" alt="Ransomware explorer: claimed attacks per week, by group, sector and country"></td>
  </tr>
  <tr>
    <td><b>Threat groups.</b> Who exploited the flaws of the last 12 months, and how they work.</td>
    <td><b>Ransomware.</b> Claimed attacks by group, sector and country. We never name a victim.</td>
  </tr>
</table>

## Practise the decision

In the [Academy](https://tiganama.com/learn) you read the situation, work on the evidence and make the call. Every answer is explained. The first module of every course is free with an account.

<p><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/academy-lesson.png" alt="An Academy lesson: mark the payment roles where one person holds duties that should be split" width="100%"></p>

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/certificate.png" alt="Sample certificate of completion with score, CPE hours and a QR code"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/monitoring-report.png" alt="Sample monitoring report: products monitored, days checked and flaws patched"></td>
  </tr>
  <tr>
    <td><b>Certificates</b> carry a QR code, so anyone can check that they are real.</td>
    <td><b>Monitoring reports</b> record what you watched, what was found and what you decided.</td>
  </tr>
</table>

<sub>Samples with made-up names. Certificates need a Plus or Pro plan. CPE hours may qualify as self-reported CPE, subject to each body's own rules. Tiganama is not an accredited CPE sponsor, and a certificate is not a professional certification.</sub>

## Build with the data

Pro members can use the same data as JSON through the Tiganama API, or give it to an AI assistant through our MCP server, which has 18 read-only tools. The [developer documentation](https://tiganama.com/developers) is open to everyone.

## Lab

Tiganama Lab is our "what's next" development workshop where we build tools that usually starts with problems we meet in our own work. We open-sourced some of these tools.

### [Moceg](https://github.com/tiganama/moceg)

**Give Moceg a data file and it works out the formulas behind the numbers, then lists the rows that break them.** It also finds patterns in free text, reconciles ledgers and bank statements, traces money flows and reads network logs.

```console
$ pip install moceg-analytics
$ moceg analyze invoices.csv

invoices: 5,000 rows, 5 columns
tax: 2 patterns (pattern depends on region)
    50.38%  tax = 0.09 × subtotal  when region in (SG)
    49.62%  tax = 0.11 × subtotal  when region in (ID)
total: 1 pattern, 13 exception rows
    99.74%  total = subtotal + tax
```

<sub>Shortened output from a made-up invoice file.</sub>

- **Private.** It runs on your own machine, with no internet connection and no AI models.
- **Light.** It needs no GPU. In [our benchmark](https://github.com/tiganama/moceg/blob/main/benchmarks/results/LATEST.md) it analysed 5 million made-up invoice rows in about 4 seconds, on 2 CPUs with 4 GB of memory.
- **Open.** MIT licence. Use it from the command line, Python or Docker.

[Get started](https://github.com/tiganama/moceg#install) · [Documentation](https://github.com/tiganama/moceg/blob/main/docs/README.md) · [Example files](https://github.com/tiganama/moceg/blob/main/docs/examples/README.md) · [Contribute](https://github.com/tiganama/moceg/blob/main/CONTRIBUTING.md)

<details>
<summary><b>Prefer a screen to a command line?</b> See Moceg Suite</summary>
<br>

[Moceg Suite](https://github.com/tiganama/moceg#moceg-suite-an-easy-to-use-gui-for-moceg-engine) puts the engine behind a spreadsheet-like screen for auditors, investigators and analysts. It is a separate commercial product that we install on your own machines.

<p><img src="https://raw.githubusercontent.com/tiganama/.github/main/profile/assets/moceg-suite.png" alt="Moceg Suite testing a formula on 4,000 payouts and finding 177 rows that do not follow it" width="100%"></p>

</details>

### RNDM

**MFA solution utilizing the physics of sound. A proximity-based security.**

After your password, the computer plays a short sound that carries a one-time code. Your phone picks it up through its microphone, so the code reaches it without a text message or a network connection. Each code works for 60 seconds.

<sub>RNDM is in development and has not been released.</sub>

## Talk to us

Bringing a team? See [Tiganama for teams](https://tiganama.com/teams). For anything else, write to [contact@tiganama.com](mailto:contact@tiganama.com) or follow us on [LinkedIn](https://www.linkedin.com/company/tiganama).

<sub>Tiganama is made by Lagguku LLC (合同会社Lagguku) in Kyoto, Japan.</sub>
