My team at [Statoil](https://www.statoil.com/) is currently building an application development platform called STaaS (Statoil Application Development Platform As A Service) that (hopefully) will be used company-wide by developers. Please note that the platform's name will change if the company's proposal to [change its name](https://www.statoil.com/en/news/15mar2018-statoil.html) is approved. We chose [Kubernetes](https://kubernetes.io/) as our deployment platform, and my team went to [KubeCon + CloudNativeCon Europe 2018](https://events.linuxfoundation.org/kubecon-eu-2018/) in Copenhagen to learn and get more insight of what is going on in the community, plus grow our network. It is a 3-day conference, and I feel quite tired attending many interesting but sometimes brain-intensive sessions.

This is my first time attending KubeCon conference, but watching the opening keynote by Dan Kohn gave me the impression that cloud native computing and Kubernetes in particular are gaining traction from cloud vendors and application developers alike. The following picture shows the increasing trend of attendance to KubeCon, where the latest event in Copenhagen attracted more than 4300 attendees.

![](images/kubecon2018/IMG_0404.jpg)
> More than 4300 attendees signed up for KubeCon + CloudNativeCon Europe 2018

I used the session scheduler portal provided by the conference to help me navigate which sessions I should attend and in which rooms. My initial planned sessions to attend can be found [here](https://kccnceu18.sched.com/dafferiantotrinugroho), and there was almost no deviation in reality (i.e. I followed my plan quite successfully).

Apart from learning the many (and often competing) components in Kubernetes, I was mainly interested in diving more into CI/CD pipelines and serverless frameworks. After all, Kelsey Hightower's keynote was all about serverless. And I was quite happy to see some alternatives to the old giant [Jenkins](https://jenkins.io/) for CI/CD pipelines, such as [Brigade](https://brigade.sh/), [Drone](https://drone.io/) and [InfraBox](https://infrabox.net/) (among others), and some of them are Kubernetes-native (that potentially can alleviate the pain of using Kubernetes plugin for Jenkins). They may not be as mature and battle-tested as Jenkins, but I have a feeling that in the Kubernetes world nothing is mature anyway, so it may be good to try them. On the serverless side, I found quite some number of frameworks that can be used on top of Kubernetes, such as [Kubeless](https://kubeless.io/), [OpenWhisk](https://openwhisk.apache.org/), [Fission](https://fission.io/) and [OpenFaaS](https://www.openfaas.com/) (among others).

In between sessions and coffee breaks, I walked through the many booths of the sponsors and talked to some of the guys about their techs and offerings. I was quite amazed to find out that some booths were purely community-supported (i.e. no company backing) such as the NodeJS stand. Out of curiosity and a bit of nostalgic feeling, I also tried the old-school Pac-Man arcade game before watching the second day keynotes.

![](images/kubecon2018/IMG_0498.JPG)
> Pac-Man!

I missed some of the second day keynotes as our team had a meeting with four Microsoft engineers. I was surprised that three of them used Mac and one used Ubuntu(!) running natively on his Surface Book. I think Microsoft has changed their tone a bit especially when it comes to selling their Azure offerings. As I was always sitting in the front-most row during keynotes, I realised that there was a huge crowd in the hall as I sneaked out to attend the meeting with Microsoft (I did not know how huge 4300 people sitting in one room can be until I saw it). I missed the keynote by Spotify, but then in one of the lunches I sat next to a Spotify engineer and asked many questions about their application infrastructure and how they make a product that is used by millions of users worldwide.

![](images/kubecon2018/IMG_0505.jpg)
> The crowd watching the second day keynotes

In general, I am very satisfied with the experience I gained during the conference. If I am asked which three talks during the conference (yes, limited to only three) that I found entertaining, then I would list them as follows.

1. [Anatomy of a Production Kubernetes Outage](https://www.youtube.com/watch?v=OUYTNywPk-s&list=PLj6h78yzYM2N8GdbjmhVU65KYm_68qBmo&index=1&t=0s) by Oliver Beattie, Monzo Bank. I really like the honesty of this talk on how an outage occurred and what the root cause was. It was also interesting to see how a small change from an empty array to null value could cause a devastating result.

![](images/kubecon2018/IMG_0473.jpg)
> A small change from empty array to null value can be devastating

2. [The Serverless and Event-Driven Future](https://www.youtube.com/watch?v=TZPPjAv12KU&index=289&list=PLj6h78yzYM2N8GdbjmhVU65KYm_68qBmo&t=0s) by Austen Collins, Serverless. Besides all the serverless hype, I really like the cloudevents demo this talk conducted. Seriously, the guy was like firing a bunch of functions on different clouds, live, and dumped the output to Twitter, and it worked! It was amusing to see the results (Watson thought a scooter is a laser-guided bomb!).

![](images/kubecon2018/IMG_0578.jpg)
> Cloudevents demo

3. [Crossing the River by Feeling the Stones](https://www.youtube.com/watch?v=xlNYYy8pzB4&index=303&t=0s&list=PLj6h78yzYM2N8GdbjmhVU65KYm_68qBmo) by Simon Wardley, Leading Edge Forum. The way he packaged the talk on strategy is just awesome and funny.

By the way, if you missed the conference, the recorded videos are available [here](https://www.youtube.com/playlist?list=PLj6h78yzYM2N8GdbjmhVU65KYm_68qBmo).

Finally, the following two pictures from one of the keynotes are quite provoking, but I somewhat understand  the main message.

![](images/kubecon2018/IMG_0425.jpg)
> No comment

![](images/kubecon2018/IMG_0426.jpg)
> Be the builders!